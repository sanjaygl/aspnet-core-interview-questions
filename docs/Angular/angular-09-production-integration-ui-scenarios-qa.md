# Angular — Production Integration & UI Scenarios — Interview Q&A

This collection preserves practical scenarios from the former catch-all guide that are not covered by the focused fundamentals, routing/forms, RxJS, Signals, or coding-practice articles. Examples use modern Angular patterns; adapt UI-library-specific details to the application.

---

### Q1. How would you implement server-side pagination, sorting, and filtering for a large data table?

**Answer:**

Keep the table state explicit (page, page size, sort, filters) and send it to the API. The server should apply filtering and sorting before pagination, and return both the current page and the total number of matching records. Do not download the entire dataset and paginate it in the browser when the dataset can grow significantly.

~~~typescript
interface PageResult<T> {
  items: T[];
  totalCount: number;
}

interface UserQuery {
  page: number;
  pageSize: number;
  sortBy: string;
  sortDirection: 'asc' | 'desc';
  search: string;
}

loadUsers(query: UserQuery): Observable<PageResult<User>> {
  let params = new HttpParams()
    .set('page', query.page)
    .set('pageSize', query.pageSize)
    .set('sortBy', query.sortBy)
    .set('sortDirection', query.sortDirection)
    .set('search', query.search);

  return this.http.get<PageResult<User>>('/api/users', { params });
}
~~~

When the query changes, reset the page to the first page where appropriate. Debounce free-text filters, cancel stale requests with switchMap, expose loading/error states, and validate sort field names on the server rather than interpolating arbitrary client input into SQL.

---

### Q2. How do you display server-side validation errors in an Angular Reactive Form?

**Answer:**

Treat client validation as an immediate usability aid and server validation as authoritative. Map the API's field errors to the matching controls, while preserving a form-level message for errors that do not belong to a single field.

~~~typescript
interface ValidationProblem {
  errors?: Record<string, string[]>;
  title?: string;
}

function applyServerErrors(
  form: FormGroup,
  problem: ValidationProblem
): void {
  for (const [field, messages] of Object.entries(problem.errors ?? {})) {
    const control = form.get(field);
    if (!control) continue;

    control.setErrors({
      ...(control.errors ?? {}),
      server: messages
    });
    control.markAsTouched();
  }
}
~~~

Clear or replace stale server errors when the user edits the affected control; otherwise an old response can leave a corrected field looking invalid. Account for differences between API property names and form control paths, nested objects, and collection indexes. Keep a separate summary for model-level errors and never display raw stack traces or internal exception details.

---

### Q3. How would you integrate WebSocket or real-time updates without leaking subscriptions?

**Answer:**

Encapsulate the connection in a service rather than opening a socket from multiple components. Define reconnection, authentication, message validation, and connection-state behavior deliberately. For simple browser WebSockets, RxJS WebSocketSubject can provide an Observable interface.

~~~typescript
@Injectable({ providedIn: 'root' })
export class LiveUpdatesService {
  private readonly socket$ = webSocket<LiveUpdate>({
    url: 'wss://example.com/updates',
    deserializer: event => JSON.parse(event.data) as LiveUpdate
  });

  readonly updates$ = this.socket$.asObservable();

  send(command: ClientCommand): void {
    this.socket$.next(command);
  }
}
~~~

Consume the stream with the async pipe or takeUntilDestroyed() in a component. In production, add reconnect with bounded backoff, heartbeat/timeout handling if required by the protocol, duplicate/out-of-order message handling, and a clear policy for refreshing expired credentials. Do not assume that a successful WebSocket connection means the user is authorized for every message; enforce authorization on the server.

---

### Q4. How do you implement optimistic UI updates safely?

**Answer:**

Update the UI immediately, retain the previous value, and reconcile with the server response. If the request fails, roll back or refetch the authoritative state. Optimistic updates are appropriate when failure is uncommon and the user can understand a temporary change; they are risky for irreversible or financially sensitive actions.

~~~typescript
async updateStatus(order: Order, status: OrderStatus): Promise<void> {
  const previous = this.orders().find(item => item.id === order.id);
  if (!previous) return;

  this.orders.update(items =>
    items.map(item => item.id === order.id ? { ...item, status } : item)
  );

  try {
    const saved = await firstValueFrom(
      this.api.updateStatus(order.id, status)
    );
    this.orders.update(items =>
      items.map(item => item.id === saved.id ? saved : item)
    );
  } catch {
    // Restore only this order; do not overwrite unrelated concurrent updates.
    this.orders.update(items =>
      items.map(item => item.id === previous.id ? previous : item)
    );
    this.errorMessage.set('The status could not be updated. Please try again.');
  }
}
~~~

For concurrent edits, a whole-list rollback can overwrite newer changes. Prefer restoring only the affected entity or refetching it. Use server-side concurrency checks (for example, a version/ETag) and idempotency where retries could repeat a command.

---

### Q5. How do you build a navigation menu based on the signed-in user's permissions?

**Answer:**

Represent menu entries as data with required permissions, then filter them using the current user's claims or permissions. Keep route guards as a separate protection layer, and always enforce authorization in the API. Hiding a menu item is only a presentation decision, not a security boundary.

~~~typescript
interface MenuItem {
  label: string;
  route: string;
  requiredPermissions: string[];
}

const menu: MenuItem[] = [
  { label: 'Orders', route: '/orders', requiredPermissions: ['orders.read'] },
  { label: 'Users', route: '/users', requiredPermissions: ['users.read'] }
];

function visibleMenu(
  permissions: ReadonlySet<string>
): MenuItem[] {
  return menu.filter(item =>
    item.requiredPermissions.every(permission => permissions.has(permission))
  );
}
~~~

Define whether a menu item requires all permissions or any permission, and how parent/child menu visibility is calculated. Avoid scattering role-name checks across templates; permission identifiers are generally more flexible than hard-coded role comparisons.

---

### Q6. What should you consider when making a custom Angular component keyboard-accessible?

**Answer:**

Use native HTML controls whenever possible because they already provide keyboard and assistive-technology behavior. For custom interactive widgets, define the expected keyboard pattern (Tab, Enter, Space, arrow keys, Escape), visible focus, accessible name, roles, and state attributes. Follow the relevant WAI-ARIA Authoring Practices pattern rather than inventing keyboard behavior.

For example, a custom button-like control should generally use a native button, not a clickable div. A menu, listbox, dialog, or grid has more complex focus-management requirements, including focus movement and restoration. Test with keyboard-only navigation and screen readers; automated accessibility checks are useful but do not replace manual testing.

---

### Q7. How do you diagnose and reduce an Angular application's bundle size?

**Answer:**

Start with a production build and inspect the generated bundle statistics rather than guessing. Identify large dependencies, duplicated packages, eagerly loaded features, and expensive assets. Then apply route-level lazy loading, remove unused dependencies, use tree-shakable imports, optimize images/fonts, and defer non-critical UI with @defer where appropriate.

Measure both initial JavaScript and lazy chunk sizes, and compare before/after using the same build configuration. Set bundle budgets in the Angular build configuration so regressions fail visibly in CI. Avoid blindly replacing libraries: verify that the alternative actually reduces the shipped bundle and does not create maintenance or accessibility costs.

---

### Q8. How would you implement polling and ensure it stops correctly?

**Answer:**

Use RxJS timers and flattening operators instead of recursive setTimeout calls. Choose the operator based on overlap behavior: exhaustMap avoids starting another request while one is active, while switchMap cancels the previous inner subscription when a new tick arrives.

~~~typescript
readonly status$ = timer(0, 10_000).pipe(
  exhaustMap(() => this.api.getStatus()),
  takeUntilDestroyed()
);
~~~

Use polling only when push-based updates are unavailable or unsuitable. Stop polling when the view is no longer active if the feature does not need background updates, handle transient failures without terminating the stream unintentionally, and respect server-provided retry guidance and rate limits.

---

### Q9. How do you implement dynamic language switching in an Angular application?

**Answer:**

First decide whether the application needs build-time/localized deployments or runtime language switching. Angular's built-in @angular/localize supports compile-time localization; runtime switching is commonly implemented with a translation service/library and locale-aware formatting. Keep translation keys stable, avoid constructing sentences by concatenating translated fragments, and localize dates, numbers, currencies, plural forms, and directionality—not just labels.

Persist the selected locale when appropriate, load translation resources asynchronously, and provide a fallback language for missing keys. Ensure server rendering and the initial client locale agree to avoid hydration mismatches or visible language flicker.

---

### Q10. How would you build breadcrumbs from Angular route metadata?

**Answer:**

Store breadcrumb labels (or translation keys) in route data, then traverse the activated route tree after navigation to construct the breadcrumb path. This is more maintainable than hard-coding URL segments because route parameters and nested route structure do not always map directly to display labels.

~~~typescript
{
  path: 'orders/:id',
  component: OrderDetailsComponent,
  data: { breadcrumb: 'Order details' }
}
~~~

Build the trail from the root route to the deepest active child, carrying forward the accumulated URL. For dynamic labels such as an order number or customer name, resolve the display value from route data or application state. Render breadcrumbs as a labelled navigation landmark with an ordered list, and mark the current page using aria-current="page".

---

### Q11. What are the key considerations when implementing drag-and-drop with Angular CDK?

**Answer:**

Use the CDK drag-and-drop directives for pointer and touch interactions, but do not assume that moving an item in the UI has persisted the new order. Update the local collection in the drop handler, send the new ordering to the API, and handle failure by restoring or reloading the authoritative order.

~~~typescript
drop(event: CdkDragDrop<Task[]>): void {
  if (event.previousContainer === event.container) {
    moveItemInArray(
      this.tasks,
      event.previousIndex,
      event.currentIndex
    );
    this.saveOrder(this.tasks.map(task => task.id));
  } else {
    transferArrayItem(
      event.previousContainer.data,
      event.container.data,
      event.previousIndex,
      event.currentIndex
    );
  }
}
~~~

Provide a keyboard-accessible alternative for reordering, announce meaningful changes to assistive technology, and validate allowed moves on the server. For cross-list moves, define what happens if the destination rejects the item or the user loses permission during the operation.

---

### Q12. How do you handle real-time updates and optimistic commands when the server can also change the same record?

**Answer:**

Treat the client as a potentially stale replica, not the source of truth. Attach a version, sequence number, or ETag to records; reconcile incoming events with local state; and ignore duplicate or older events. If an optimistic command conflicts with a server update, show the authoritative state and provide a clear retry or refresh path rather than silently overwriting it.

Keep command acknowledgements distinct from broadcast events: an acknowledgement confirms the caller's command was accepted, while a broadcast may describe a change made by another user or process. This distinction is especially important in collaborative dashboards and operational applications.
