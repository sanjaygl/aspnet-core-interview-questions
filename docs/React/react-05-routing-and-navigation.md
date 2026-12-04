# React Routing and Navigation — Interview Q&A

React focuses on building UI; routing is commonly provided by a routing library or application framework. These questions cover concepts that apply regardless of the particular router.

### Q1. What is client-side routing?

**Short answer:** Client-side routing changes the visible page based on the URL without requesting a completely new HTML document for every navigation.

**Detailed explanation**

A router listens to navigation changes, matches the current URL to a route definition, and renders the corresponding component tree. It commonly uses the browser History API to update the URL while keeping the application running.

Client-side routing still needs server configuration. If a user refreshes a nested URL such as `/employees/42`, the server must return the application entry point or an appropriate server-rendered response rather than a generic 404.

**Example scenario**

A route map might associate:
- `/employees` with the employee list.
- `/employees/42` with the employee details page.
- `/settings` with the settings page.

### Q2. What is the difference between a route and a link?

**Short answer:** A route maps a URL pattern to UI or route behavior. A link represents a navigable destination.

**Detailed explanation**

A route definition tells the router what should render for a URL. A link lets a user navigate to that URL. Use real link semantics so browser features such as opening in a new tab, copying a link, and keyboard navigation work as expected.

Do not use a clickable `div` as a replacement for a link unless there is a compelling reason and all expected keyboard and accessibility behavior is implemented.

### Q3. What are nested routes?

**Short answer:** Nested routes represent parent-child page structure. A parent route can render shared layout while a child route renders inside a designated outlet.

**Detailed explanation**

For example, an employee area may have a shared sidebar and header, while the selected child route displays the employee list, profile, or attendance history. The shared layout remains in place as the nested page changes.

**Conceptual route tree**

```text
/employees
  /employees/list
  /employees/:employeeId
  /employees/:employeeId/attendance
```

This structure avoids repeating the same layout for each page.

### Q4. What is the difference between route parameters and query parameters?

**Short answer:** Route parameters are part of the path and commonly identify a resource. Query parameters follow the question mark and commonly represent optional filters or view settings.

**Example**

```text
/employees/42?tab=attendance&page=2
```

- `42` is the employee route parameter.
- `tab=attendance` and `page=2` are query parameters.

**Detailed explanation**

Use path parameters for the identity of the resource being viewed. Use query parameters for state that should be shareable, bookmarkable, or restored by refreshing the page, such as sorting, filters, and pagination.

### Q5. Where should navigation-related state live?

**Short answer:** Put state in the URL when it should be shareable or survive reloads. Keep temporary interaction state local when it does not need to be represented in the URL.

**Detailed explanation**

A search term, selected category, or page number often belongs in query parameters because users may want to bookmark or share the current view. A temporary dropdown-open flag usually belongs in component state.

Avoid duplicating URL state and local state without a clear synchronization strategy. Two sources of truth can drift apart.

### Q6. How do you protect a route that requires authentication?

**Short answer:** Check the user's authentication and authorization state before rendering protected UI, and redirect or show an access-denied page when appropriate. The server must still enforce authorization.

**Detailed explanation**

A client-side route guard improves the user experience by avoiding navigation to pages the user cannot use. It is not a security boundary: a user can bypass client-side code and call an API directly.

Every protected backend endpoint must independently verify identity, permissions, and resource access. The UI should also handle loading while authentication status is being resolved, rather than briefly displaying the wrong page.

**Example flow**

1. Read the current authentication status.
2. While it is unknown, show a loading state.
3. If unauthenticated, navigate to sign-in and preserve the intended destination where appropriate.
4. If authenticated but not authorized, show an access-denied page.
5. Allow the server to enforce the same authorization policy on API calls.

### Q7. How should a React application handle an unknown URL?

**Short answer:** Define a catch-all or not-found route that displays a clear 404 page and offers navigation to a valid area.

**Detailed explanation**

Redirecting every unknown URL to the home page can hide broken links and make debugging harder. A not-found page should explain that the resource or route could not be found and provide a useful next step.

Also distinguish a route that does not exist from a valid route whose requested resource does not exist. For example, `/employees/9999` may match a valid route but return a resource-level 404 from the API.

### Q8. What is route-based code splitting?

**Short answer:** Route-based code splitting loads the JavaScript for a page or feature when that route is needed rather than including every page in the initial bundle.

**Detailed explanation**

Large applications often have areas that most users do not visit immediately. Loading those areas on demand can reduce initial download and parsing work. The trade-off is that navigation to a deferred route may need a loading fallback and must handle failed chunk downloads.

Use meaningful feature or route boundaries rather than creating a separate chunk for every tiny component.

### Q9. How do you handle navigation after a form is submitted?

**Short answer:** After a successful submission, navigate to the relevant destination and preserve enough context for the user to understand the result.

**Detailed explanation**

For example, after creating an employee, the application may navigate to the new employee's details page or back to the employee list with a success message. Do not navigate before the operation succeeds unless the UI deliberately uses an optimistic workflow.

The destination should be consistent with the application's navigation model and should not be derived from untrusted arbitrary input.

## Quick revision

- The URL should represent shareable navigation state.
- Nested routes help share layouts across related pages.
- Route guards improve UX but do not secure backend APIs.
- Handle unknown routes and missing resources distinctly.
- Split large route areas when it improves initial loading without creating excessive chunks.
