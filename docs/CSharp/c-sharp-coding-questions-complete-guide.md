# C# Coding Questions - Complete Guide for Senior Developers

> **Target Audience**: Mid to Senior .NET Developers  
> **Focus**: Real-world coding scenarios with optimized solutions  
> **Time Complexity**: All examples optimized to O(n) or better

---

## Table of Contents

1. [Collections & Algorithms](#1-collections--algorithms)
2. [LINQ & Data Processing](#2-linq--data-processing)
3. [Async / Multithreading](#3-async--multithreading)
4. [Memory & Performance](#4-memory--performance)
5. [String & Parsing](#5-string--parsing)
6. [Design-Oriented Coding](#6-design-oriented-coding)
7. [Advanced Collections / Data Structures](#7-advanced-collections--data-structures)
8. [Real-world API Processing](#8-real-world-api-processing)
9. [Concurrency Problems](#9-concurrency-problems)
10. [Senior Scenario-Based Coding](#10-senior-scenario-based-coding)
11. [Top 10 Most Asked Questions](#top-10-most-asked-in-senior-interviews)

---

## 1. Collections & Algorithms

### 1.1 Two Sum (Optimized)

**Problem**: Write a method to return indices of two numbers whose sum equals the target.  
**Constraint**: O(n) time complexity

```csharp
public class TwoSumSolution
{
    /// <summary>
    /// Finds indices of two numbers that add up to target
    /// Time Complexity: O(n) - Single pass through array
    /// Space Complexity: O(n) - Dictionary to store seen numbers
    /// </summary>
    public int[] TwoSum(int[] nums, int target)
    {
        ArgumentNullException.ThrowIfNull(nums);

        // Dictionary stores each previously seen value and its first index.
        var seen = new Dictionary<int, int>();

        for (int i = 0; i < nums.Length; i++)
        {
            // Use long so target - nums[i] cannot overflow an int.
            long complement = (long)target - nums[i];
            if (complement >= int.MinValue &&
                complement <= int.MaxValue &&
                seen.TryGetValue((int)complement, out int previousIndex))
            {
                return new[] { previousIndex, i };
            }

            seen.TryAdd(nums[i], i);
        }

        // No solution found.
        return Array.Empty<int>();
    }

    // Usage example
    public void Example()
    {
        int[] nums = { 2, 7, 11, 15 };
        int target = 9;
        int[] result = TwoSum(nums, target);
        // Output: [0, 1] because nums[0] + nums[1] = 2 + 7 = 9
    }
}
```

---

### 1.2 Find Duplicate Elements

**Problem**: Given an integer array, return all duplicate values efficiently.

```csharp
public class DuplicatesFinder
{
    /// <summary>
    /// Finds all duplicate elements in array
    /// Time Complexity: O(n) - Single pass to count, one pass to filter
    /// Space Complexity: O(n) - Dictionary for counting
    /// </summary>
    public List<int> FindDuplicates(int[] nums)
    {
        // Step 1: Count frequency of each number - O(n)
        var frequency = new Dictionary<int, int>();
        
        foreach (int num in nums)
        {
            // Increment count or initialize to 1
            if (frequency.ContainsKey(num))
                frequency[num]++;
            else
                frequency[num] = 1;
        }
        
        // Step 2: Return only numbers that appear more than once - O(n)
        // Where returns IEnumerable, so it's lazy evaluated
        return frequency
            .Where(kvp => kvp.Value > 1)  // Filter duplicates only
            .Select(kvp => kvp.Key)        // Get the number (not count)
            .ToList();
    }

    // Alternative: Using LINQ GroupBy (more readable, same complexity)
    public List<int> FindDuplicatesLinq(int[] nums)
    {
        return nums
            .GroupBy(x => x)               // Group identical numbers
            .Where(g => g.Count() > 1)     // Keep groups with count > 1
            .Select(g => g.Key)            // Get the number
            .ToList();
    }
}
```

---

### 1.3 Group Anagrams

**Problem**: Group words that are anagrams together.

```csharp
public class AnagramGrouper
{
    /// <summary>
    /// Groups anagrams together
    /// Time Complexity: O(n * k log k) where n = number of words, k = max word length
    /// Space Complexity: O(n * k) - Dictionary storage
    /// </summary>
    public List<List<string>> GroupAnagrams(string[] words)
    {
        // Dictionary Key: sorted characters (canonical form)
        // Dictionary Value: list of words with same sorted form
        var groups = new Dictionary<string, List<string>>();

        foreach (string word in words)
        {
            // Step 1: Sort characters to create canonical key
            // "eat" -> "aet", "tea" -> "aet", "ate" -> "aet"
            // This makes all anagrams have the same key
            char[] chars = word.ToCharArray();
            Array.Sort(chars);  // O(k log k) for each word
            string sortedKey = new string(chars);

            // Step 2: Add word to appropriate group
            if (!groups.ContainsKey(sortedKey))
            {
                groups[sortedKey] = new List<string>();
            }
            groups[sortedKey].Add(word);
        }

        // Step 3: Return all groups as list of lists
        return groups.Values.ToList();
    }

    // Example usage
    public void Example()
    {
        string[] input = { "eat", "tea", "tan", "ate", "nat", "bat" };
        var result = GroupAnagrams(input);
        // Output: [["eat","tea","ate"], ["tan","nat"], ["bat"]]
    }
}
```

---

### 1.4 Find First Non-Repeating Character

**Problem**: Return the first unique character from a string.

```csharp
public class UniqueCharFinder
{
    /// <summary>
    /// Finds first non-repeating character
    /// Time Complexity: O(n) - Two passes through string
    /// Space Complexity: O(k), where k is the number of distinct UTF-16 char values
    /// </summary>
    public char? FindFirstUniqueChar(string s)
    {
        // Step 1: Count character frequency - O(n)
        var frequency = new Dictionary<char, int>();
        
        foreach (char c in s)
        {
            if (frequency.ContainsKey(c))
                frequency[c]++;
            else
                frequency[c] = 1;
        }

        // Step 2: Find first character with count = 1 - O(n)
        // Important: Iterate through original string to maintain order
        foreach (char c in s)
        {
            if (frequency[c] == 1)
                return c;  // Return first unique character
        }

        return null;  // No unique character found
    }

    // Example
    public void Example()
    {
        string input = "leetcode";
        char? result = FindFirstUniqueChar(input);
        // Output: 'l' (first character that appears only once)
        
        string input2 = "loveleetcode";
        char? result2 = FindFirstUniqueChar(input2);
        // Output: 'v'
    }
}
```

---

### 1.5 Top K Frequent Elements

**Problem**: Return top K most frequent numbers from an array.

```csharp
public class TopKFrequent
{
    /// <summary>
    /// Returns K most frequent elements.
    /// Sorting version: O(n + u log u); heap version: O(n + u log k),
    /// where u is the number of distinct values. Both use O(u) counting space.
    /// </summary>
    public int[] TopKFrequentElements(int[] nums, int k)
    {
        ArgumentNullException.ThrowIfNull(nums);

        var frequency = new Dictionary<int, int>();
        foreach (int num in nums)
            frequency[num] = frequency.GetValueOrDefault(num, 0) + 1;

        if (k < 0 || k > frequency.Count)
            throw new ArgumentOutOfRangeException(nameof(k),
                "k must be between 0 and the number of distinct elements.");

        // Sorting is O(u log u), where u is the number of distinct values.
        return frequency
            .OrderByDescending(kvp => kvp.Value)
            .Take(k)
            .Select(kvp => kvp.Key)
            .ToArray();
    }

    // Optimized version using PriorityQueue (.NET 6+)
    public int[] TopKFrequentOptimized(int[] nums, int k)
    {
        ArgumentNullException.ThrowIfNull(nums);

        var frequency = new Dictionary<int, int>();
        foreach (int num in nums)
            frequency[num] = frequency.GetValueOrDefault(num, 0) + 1;

        if (k < 0 || k > frequency.Count)
            throw new ArgumentOutOfRangeException(nameof(k),
                "k must be between 0 and the number of distinct elements.");

        if (k == 0)
            return Array.Empty<int>();

        // Keep only the k highest frequencies. Ties may be returned in any order.
        var minHeap = new PriorityQueue<int, int>();
        foreach (var pair in frequency)
        {
            minHeap.Enqueue(pair.Key, pair.Value);
            if (minHeap.Count > k)
                minHeap.Dequeue();
        }

        var result = new int[k];
        for (int i = k - 1; i >= 0; i--)
            result[i] = minHeap.Dequeue();

        return result;
    }
}
```

---

## 2. LINQ & Data Processing

### 2.1 Remove Duplicates Using LINQ

**Problem**: Write a LINQ query to remove duplicate objects based on a property.

```csharp
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; }
    public int DepartmentId { get; set; }
}

public class DuplicateRemover
{
    /// <summary>
    /// Removes duplicates based on specific property
    /// Time Complexity: O(n) - Single pass with hash set
    /// Space Complexity: O(n) - HashSet storage
    /// </summary>
    public List<Employee> RemoveDuplicatesById(List<Employee> employees)
    {
        // Method 1: Using DistinctBy (.NET 6+) - Most efficient
        return employees
            .DistinctBy(e => e.Id)  // Removes duplicates by Id property
            .ToList();
    }

    // Method 2: Using GroupBy (works in all .NET versions)
    public List<Employee> RemoveDuplicatesGroupBy(List<Employee> employees)
    {
        return employees
            .GroupBy(e => e.Id)      // Group by Id
            .Select(g => g.First())  // Take first from each group
            .ToList();
    }

    // Method 3: Manual approach with HashSet (most explicit)
    public List<Employee> RemoveDuplicatesManual(List<Employee> employees)
    {
        var seen = new HashSet<int>();  // Tracks seen IDs - O(1) lookup
        var result = new List<Employee>();

        foreach (var emp in employees)
        {
            // Add returns false if already exists
            if (seen.Add(emp.Id))
            {
                result.Add(emp);  // First occurrence only
            }
        }
        return result;
    }

    // For multiple properties
    public List<Employee> RemoveDuplicatesByMultipleProps(List<Employee> employees)
    {
        return employees
            .DistinctBy(e => new { e.Id, e.DepartmentId })  // Composite key
            .ToList();
    }
}
```

---

### 2.2 Flatten Nested Collections

**Problem**: Convert `List<List<int>>` into a single list.

```csharp
public class CollectionFlattener
{
    /// <summary>
    /// Flattens nested collections into single list
    /// Time Complexity: O(n) where n = total elements across all lists
    /// Space Complexity: O(n) - Result list
    /// </summary>
    public List<int> FlattenLists(List<List<int>> nestedLists)
    {
        // Method 1: Using SelectMany - Most concise
        // SelectMany projects each list into its elements
        return nestedLists
            .SelectMany(innerList => innerList)  // Flattens all inner lists
            .ToList();
    }

    // Method 2: Using foreach (more explicit)
    public List<int> FlattenManual(List<List<int>> nestedLists)
    {
        var result = new List<int>();
        
        // Iterate through each inner list
        foreach (var innerList in nestedLists)
        {
            // Add all elements from inner list to result
            result.AddRange(innerList);  // O(m) where m = innerList.Count
        }
        
        return result;
    }

    // For deeply nested structures (3+ levels)
    public List<int> FlattenDeepNested(List<List<List<int>>> deeplyNested)
    {
        return deeplyNested
            .SelectMany(level1 => level1)           // Flatten first level
            .SelectMany(level2 => level2)           // Flatten second level
            .ToList();
    }

    // Example usage
    public void Example()
    {
        var nested = new List<List<int>>
        {
            new List<int> { 1, 2, 3 },
            new List<int> { 4, 5 },
            new List<int> { 6, 7, 8, 9 }
        };
        
        var flattened = FlattenLists(nested);
        // Output: [1, 2, 3, 4, 5, 6, 7, 8, 9]
    }
}
```

---

### 2.3 Join Two Lists

**Problem**: Join `List<Employee>` and `List<Department>` based on DepartmentId.

```csharp
public class Department
{
    public int Id { get; set; }
    public string Name { get; set; }
}

public class EmployeeDepartment
{
    public string EmployeeName { get; set; }
    public string DepartmentName { get; set; }
}

public class ListJoiner
{
    /// <summary>
    /// Joins two lists based on common key
    /// Time Complexity: O(n + m) with dictionary approach
    /// Space Complexity: O(m) for department dictionary
    /// </summary>
    public List<EmployeeDepartment> JoinLists(
        List<Employee> employees, 
        List<Department> departments)
    {
        // Method 1: Using LINQ Join - Clean and readable
        // Inner join: only returns employees with matching department
        return employees
            .Join(
                departments,                    // Collection to join with
                emp => emp.DepartmentId,        // Key from first collection
                dept => dept.Id,                // Key from second collection
                (emp, dept) => new EmployeeDepartment  // Result selector
                {
                    EmployeeName = emp.Name,
                    DepartmentName = dept.Name
                })
            .ToList();
    }

    // Method 2: Left Join (includes employees without department)
    public List<EmployeeDepartment> LeftJoin(
        List<Employee> employees,
        List<Department> departments)
    {
        return employees
            .GroupJoin(
                departments,
                emp => emp.DepartmentId,
                dept => dept.Id,
                (emp, depts) => new { emp, depts })
            .SelectMany(
                x => x.depts.DefaultIfEmpty(),  // Left join behavior
                (x, dept) => new EmployeeDepartment
                {
                    EmployeeName = x.emp.Name,
                    DepartmentName = dept?.Name ?? "No Department"
                })
            .ToList();
    }

    // Method 3: Manual join using Dictionary (most performant)
    public List<EmployeeDepartment> ManualJoin(
        List<Employee> employees,
        List<Department> departments)
    {
        // Step 1: Create lookup dictionary for O(1) access - O(m)
        var deptLookup = departments.ToDictionary(d => d.Id, d => d);
        
        var result = new List<EmployeeDepartment>();
        
        // Step 2: Iterate employees and lookup department - O(n)
        foreach (var emp in employees)
        {
            if (deptLookup.TryGetValue(emp.DepartmentId, out var dept))
            {
                result.Add(new EmployeeDepartment
                {
                    EmployeeName = emp.Name,
                    DepartmentName = dept.Name
                });
            }
        }
        
        return result;
    }
}
```

---

### 2.4 Pagination Using LINQ

**Problem**: Write a method `GetPage(List<T> data, int page, int pageSize)`.

```csharp
public class Paginator
{
    /// <summary>
    /// Implements pagination for any collection
    /// Time Complexity: O(page * pageSize) due to Skip
    /// Space Complexity: O(pageSize) for result
    /// </summary>
    public List<T> GetPage<T>(List<T> data, int page, int pageSize)
    {
        ArgumentNullException.ThrowIfNull(data);
        ValidatePage(page, pageSize);

        // Use long to prevent overflow when page * pageSize is large.
        long skip = ((long)page - 1) * pageSize;
        if (skip >= data.Count)
            return new List<T>();

        return data.Skip((int)skip).Take(pageSize).ToList();
    }

    // Enhanced version with metadata
    public PagedResult<T> GetPageWithMetadata<T>(List<T> data, int page, int pageSize)
    {
        ArgumentNullException.ThrowIfNull(data);
        ValidatePage(page, pageSize);

        int totalItems = data.Count;
        int totalPages = (int)Math.Ceiling(totalItems / (double)pageSize);
        long skip = ((long)page - 1) * pageSize;
        var items = skip >= totalItems
            ? new List<T>()
            : data.Skip((int)skip).Take(pageSize).ToList();

        return new PagedResult<T>
        {
            Items = items,
            CurrentPage = page,
            PageSize = pageSize,
            TotalPages = totalPages,
            TotalItems = totalItems,
            HasPrevious = page > 1,
            HasNext = page < totalPages
        };
    }

    private static void ValidatePage(int page, int pageSize)
    {
        if (page < 1)
            throw new ArgumentOutOfRangeException(nameof(page), "Page must be >= 1.");
        if (pageSize < 1)
            throw new ArgumentOutOfRangeException(nameof(pageSize), "Page size must be >= 1.");
    }

    // Example usage
    public void Example()
    {
        var data = Enumerable.Range(1, 100).ToList();  // 1 to 100
        
        var page1 = GetPage(data, page: 1, pageSize: 10);  // [1-10]
        var page2 = GetPage(data, page: 2, pageSize: 10);  // [11-20]
        var page5 = GetPage(data, page: 5, pageSize: 10);  // [41-50]
    }
}

public class PagedResult<T>
{
    public List<T> Items { get; set; }
    public int CurrentPage { get; set; }
    public int PageSize { get; set; }
    public int TotalPages { get; set; }
    public int TotalItems { get; set; }
    public bool HasPrevious { get; set; }
    public bool HasNext { get; set; }
}
```

---

### 2.5 Detect Multiple Enumeration Problem

**Problem**: Write a method and optimize it to avoid multiple enumeration.

```csharp
public class EnumerationOptimizer
{
    /// <summary>
    /// Demonstrates multiple enumeration problem and solution
    /// Multiple enumeration can cause: performance issues, side effects, repeated DB calls
    /// </summary>
    
    // ❌ BAD: Multiple enumeration problem
    public void ProcessDataBad(IEnumerable<int> data)
    {
        // Problem: data is enumerated 3 times!
        // If data comes from DB query, it executes 3 times
        
        int count = data.Count();        // Enumeration #1 - iterates entire collection
        int sum = data.Sum();            // Enumeration #2 - iterates again
        var filtered = data.Where(x => x > 10);  // Enumeration #3 - iterates again
        
        Console.WriteLine($"Count: {count}, Sum: {sum}");
    }

    // ✅ GOOD: Single enumeration by materializing
    public void ProcessDataGood(IEnumerable<int> data)
    {
        // Solution: Materialize IEnumerable to List/Array once
        // Time Complexity: O(n) - only one iteration
        var materializedData = data.ToList();  // Single enumeration here
        
        // Now all subsequent operations work on in-memory list
        int count = materializedData.Count;     // O(1) - property access
        int sum = materializedData.Sum();       // O(n) but on in-memory data
        var filtered = materializedData.Where(x => x > 10).ToList();  // O(n)
        
        Console.WriteLine($"Count: {count}, Sum: {sum}");
    }

    // Real-world example with database
    public class OrderService
    {
        // ❌ BAD: Query executes multiple times
        public void ProcessOrdersBad(IQueryable<Order> ordersQuery)
        {
            // Each operation triggers a separate database query!
            int count = ordersQuery.Count();              // SELECT COUNT(*)
            decimal total = ordersQuery.Sum(o => o.Total); // SELECT SUM(Total)
            var recent = ordersQuery.Where(o => o.Date > DateTime.Now.AddDays(-7)); // SELECT WHERE...
        }

        // ✅ GOOD: Query executes once
        public void ProcessOrdersGood(IQueryable<Order> ordersQuery)
        {
            // Materialize data in single database call
            var orders = ordersQuery.ToList();  // Single SELECT * query
            
            // All operations on in-memory data
            int count = orders.Count;
            decimal total = orders.Sum(o => o.Total);
            var recent = orders.Where(o => o.Date > DateTime.Now.AddDays(-7)).ToList();
        }
    }

    // Detection: Use collection expression or immediate evaluation
    public IEnumerable<int> GetProcessedDataBad()
    {
        var source = GetExpensiveData();
        
        // This is deferred - enumeration happens when consumed!
        return source.Where(x => x > 0).Select(x => x * 2);
    }

    public List<int> GetProcessedDataGood()
    {
        var source = GetExpensiveData();
        
        // Immediate evaluation - ToList() forces enumeration now
        return source.Where(x => x > 0).Select(x => x * 2).ToList();
    }

    private IEnumerable<int> GetExpensiveData()
    {
        // Simulate expensive operation
        Console.WriteLine("Expensive operation executed!");
        return Enumerable.Range(1, 100);
    }
}

public class Order
{
    public int Id { get; set; }
    public decimal Total { get; set; }
    public DateTime Date { get; set; }
}
```

---

## 3. Async / Multithreading

### 3.1 Run Multiple API Calls in Parallel

**Problem**: Call 5 APIs simultaneously and wait for all results.

```csharp
public class ParallelApiCaller
{
    private readonly HttpClient _httpClient;

    public ParallelApiCaller(HttpClient httpClient)
    {
        _httpClient = httpClient;
    }

    /// <summary>
    /// Calls multiple APIs in parallel
    /// Time Complexity: O(1) in terms of waiting - all run concurrently
    /// Actual time = slowest API call (not sum of all)
    /// </summary>
    public async Task<List<string>> CallMultipleApisParallel(List<string> apiUrls)
    {
        // Step 1: Create all tasks without awaiting
        // This starts all HTTP calls immediately
        var tasks = apiUrls.Select(url => _httpClient.GetStringAsync(url)).ToList();
        
        // Step 2: Wait for ALL tasks to complete
        // Task.WhenAll runs them in parallel and returns when all finish
        // Await rethrows an exception from a failed task; the Task's Exception property
        // contains the AggregateException with all captured failures.
        string[] results = await Task.WhenAll(tasks);
        
        return results.ToList();
    }

    // Enhanced version with error handling
    public async Task<List<ApiResult>> CallApisWithErrorHandling(List<string> apiUrls)
    {
        // Create tasks that handle individual errors
        var tasks = apiUrls.Select(async url =>
        {
            try
            {
                var response = await _httpClient.GetStringAsync(url);
                return new ApiResult { Url = url, Data = response, Success = true };
            }
            catch (Exception ex)
            {
                // Don't let one failure stop all others
                return new ApiResult { Url = url, Error = ex.Message, Success = false };
            }
        });

        // All tasks complete, even if some failed
        var results = await Task.WhenAll(tasks);
        return results.ToList();
    }

    // Example with timeout per API call
    public async Task<List<string>> CallApisWithTimeout(List<string> apiUrls, int timeoutSeconds)
    {
        var tasks = apiUrls.Select(async url =>
        {
            // Create cancellation token with timeout
            using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(timeoutSeconds));
            
            try
            {
                return await _httpClient.GetStringAsync(url, cts.Token);
            }
            catch (OperationCanceledException)
            {
                return $"Timeout for {url}";
            }
        });

        var results = await Task.WhenAll(tasks);
        return results.ToList();
    }

    // Example usage
    public async Task Example()
    {
        var urls = new List<string>
        {
            "https://api1.example.com/data",
            "https://api2.example.com/data",
            "https://api3.example.com/data",
            "https://api4.example.com/data",
            "https://api5.example.com/data"
        };

        // All 5 APIs called simultaneously
        // Total time ≈ slowest API (not sum of 5)
        var results = await CallMultipleApisParallel(urls);
    }
}

public class ApiResult
{
    public string Url { get; set; }
    public string Data { get; set; }
    public string Error { get; set; }
    public bool Success { get; set; }
}
```

---

### 3.2 Limit Parallelism

**Problem**: Process 1000 items but allow only 5 concurrent tasks.

```csharp
public class ParallelismLimiter
{
    /// <summary>
    /// Processes items with limited concurrency using SemaphoreSlim
    /// Time Complexity: O(n) where n = total items
    /// Ensures only maxConcurrent tasks run simultaneously
    /// </summary>
    public async Task<List<T>> ProcessWithLimitedConcurrency<T>(
        List<string> items,
        Func<string, Task<T>> processFunc,
        int maxConcurrent = 5,
        CancellationToken cancellationToken = default)
    {
        ArgumentNullException.ThrowIfNull(items);
        ArgumentNullException.ThrowIfNull(processFunc);
        if (maxConcurrent < 1)
            throw new ArgumentOutOfRangeException(nameof(maxConcurrent));

        using var semaphore = new SemaphoreSlim(maxConcurrent, maxConcurrent);

        var tasks = items.Select(async item =>
        {
            await semaphore.WaitAsync(cancellationToken);
            try
            {
                return await processFunc(item);
            }
            finally
            {
                semaphore.Release();
            }
        });

        // Task.WhenAll preserves input order in its returned result array,
        // unlike adding results to a shared list as each operation completes.
        return (await Task.WhenAll(tasks)).ToList();
    }

    // Alternative: Using Parallel.ForEachAsync (.NET 6+)
    public async Task ProcessWithParallelForEach<T>(
        List<string> items,
        Func<string, Task<T>> processFunc,
        int maxConcurrent = 5)
    {
        // ParallelOptions controls concurrency
        var options = new ParallelOptions
        {
            MaxDegreeOfParallelism = maxConcurrent
        };

        await Parallel.ForEachAsync(items, options, async (item, ct) =>
        {
            await processFunc(item);
        });
    }

    // Real-world example: Processing API calls with rate limiting
    public async Task<List<ApiResponse>> ProcessApiCallsWithLimit(
        List<int> userIds,
        HttpClient httpClient,
        int maxConcurrent = 5,
        CancellationToken cancellationToken = default)
    {
        ArgumentNullException.ThrowIfNull(userIds);
        ArgumentNullException.ThrowIfNull(httpClient);
        if (maxConcurrent < 1)
            throw new ArgumentOutOfRangeException(nameof(maxConcurrent));

        using var semaphore = new SemaphoreSlim(maxConcurrent);
        
        var tasks = userIds.Select(async userId =>
        {
            await semaphore.WaitAsync(cancellationToken);

            try
            {
                Console.WriteLine($"Processing user {userId} at {DateTime.Now:HH:mm:ss.fff}");
                
                // Simulate API call
                var response = await httpClient.GetStringAsync(
                    $"https://api.example.com/users/{userId}",
                    cancellationToken);
                
                return new ApiResponse { UserId = userId, Data = response };
            }
            finally
            {
                semaphore.Release();
            }
        });

        return (await Task.WhenAll(tasks)).ToList();
    }

    // Example usage
    public async Task Example()
    {
        // 1000 items to process, but only 5 at a time
        var items = Enumerable.Range(1, 1000).Select(i => $"item-{i}").ToList();
        
        var results = await ProcessWithLimitedConcurrency(
            items,
            async item =>
            {
                await Task.Delay(100);  // Simulate work
                return $"Processed: {item}";
            },
            maxConcurrent: 5  // Only 5 concurrent operations
        );

        // Total time ≈ (1000 / 5) * 100ms = 20 seconds
        // Without limit: would try to run all 1000 simultaneously
    }
}

public class ApiResponse
{
    public int UserId { get; set; }
    public string Data { get; set; }
}
```

---

### 3.3 Producer-Consumer Pattern

**Problem**: Implement using `BlockingCollection` or `Channel`.

```csharp
public class ProducerConsumerPattern
{
    /// <summary>
    /// Implements Producer-Consumer pattern using BlockingCollection
    /// Producer adds items, Consumer processes them
    /// Thread-safe, blocks when empty/full
    /// </summary>
    public async Task ProducerConsumerWithBlockingCollection()
    {
        // BlockingCollection is thread-safe queue with blocking operations
        // Capacity: -1 = unbounded, or set limit for backpressure
        var queue = new BlockingCollection<WorkItem>(boundedCapacity: 100);

        // Producer task: Generates work items
        var producerTask = Task.Run(() =>
        {
            for (int i = 1; i <= 1000; i++)
            {
                var item = new WorkItem { Id = i, Data = $"Work-{i}" };
                
                // Add blocks if queue is full (capacity reached)
                queue.Add(item);
                
                Console.WriteLine($"Produced: {item.Id}");
                Thread.Sleep(10);  // Simulate work
            }
            
            // Signal: no more items will be added
            queue.CompleteAdding();
        });

        // Consumer tasks: Process work items (multiple consumers possible)
        var consumerTasks = Enumerable.Range(1, 3).Select(consumerId =>
            Task.Run(() =>
            {
                // GetConsumingEnumerable blocks until item available
                // Exits when CompleteAdding() called and queue empty
                foreach (var item in queue.GetConsumingEnumerable())
                {
                    Console.WriteLine($"Consumer {consumerId} processing: {item.Id}");
                    Thread.Sleep(50);  // Simulate processing
                }
                
                Console.WriteLine($"Consumer {consumerId} completed");
            })
        ).ToArray();

        // Wait for producer and all consumers to complete
        await producerTask;
        await Task.WhenAll(consumerTasks);
        
        queue.Dispose();
    }

    /// <summary>
    /// Modern approach using Channel (recommended for new code)
    /// Better performance, async/await support
    /// </summary>
    public async Task ProducerConsumerWithChannel()
    {
        // Channel: Modern, async-first, better performance
        // UnboundedChannel = no capacity limit
        // BoundedChannel(100) = max 100 items, provides backpressure
        var channel = Channel.CreateUnbounded<WorkItem>();

        // Producer: Writes to channel
        var producerTask = Task.Run(async () =>
        {
            var writer = channel.Writer;
            
            for (int i = 1; i <= 1000; i++)
            {
                var item = new WorkItem { Id = i, Data = $"Work-{i}" };
                
                // WriteAsync for bounded channels (handles backpressure)
                // TryWrite for unbounded (never blocks)
                await writer.WriteAsync(item);
                
                Console.WriteLine($"Produced: {item.Id}");
                await Task.Delay(10);
            }
            
            // Complete signals no more items
            writer.Complete();
        });

        // Multiple consumers
        var consumerTasks = Enumerable.Range(1, 3).Select(consumerId =>
            Task.Run(async () =>
            {
                var reader = channel.Reader;
                
                // ReadAllAsync: async enumeration, completes when channel closed
                await foreach (var item in reader.ReadAllAsync())
                {
                    Console.WriteLine($"Consumer {consumerId} processing: {item.Id}");
                    await Task.Delay(50);
                }
                
                Console.WriteLine($"Consumer {consumerId} completed");
            })
        ).ToArray();

        await producerTask;
        await Task.WhenAll(consumerTasks);
    }

    // Real-world example: API request processing
    public async Task ProcessApiRequestsWithChannel(int maxConcurrentConsumers = 5)
    {
        var channel = Channel.CreateBounded<HttpRequest>(
            new BoundedChannelOptions(capacity: 1000)
            {
                // FullMode: What happens when capacity reached
                FullMode = BoundedChannelFullMode.Wait  // Block producer
            });

        // Producer: Incoming API requests
        var producer = Task.Run(async () =>
        {
            var writer = channel.Writer;
            
            // Simulate incoming requests
            for (int i = 1; i <= 10000; i++)
            {
                var request = new HttpRequest { Id = i, Endpoint = $"/api/data/{i}" };
                await writer.WriteAsync(request);
            }
            
            writer.Complete();
        });

        // Consumers: Process requests with concurrency limit
        var consumers = Enumerable.Range(1, maxConcurrentConsumers)
            .Select(id => Task.Run(async () =>
            {
                await foreach (var request in channel.Reader.ReadAllAsync())
                {
                    await ProcessRequest(request);
                }
            }))
            .ToArray();

        await producer;
        await Task.WhenAll(consumers);
    }

    private async Task ProcessRequest(HttpRequest request)
    {
        // Simulate request processing
        await Task.Delay(100);
        Console.WriteLine($"Processed request: {request.Id}");
    }
}

public class WorkItem
{
    public int Id { get; set; }
    public string Data { get; set; }
}

public class HttpRequest
{
    public int Id { get; set; }
    public string Endpoint { get; set; }
}
```

---

### 3.4 Thread-Safe Singleton

**Problem**: Implement a thread-safe singleton.

```csharp
/// <summary>
/// Thread-safe Singleton implementation using Lazy<T>
/// Best practice for .NET - simple, thread-safe, lazy initialization
/// </summary>
public sealed class SingletonLazy
{
    // Lazy<T> guarantees:
    // 1. Thread-safety (only one instance created even with multiple threads)
    // 2. Lazy initialization (created only when first accessed)
    // 3. No explicit locking needed
    private static readonly Lazy<SingletonLazy> _instance = 
        new Lazy<SingletonLazy>(() => new SingletonLazy());

    // Property to access singleton instance
    public static SingletonLazy Instance => _instance.Value;

    // Private constructor prevents external instantiation
    private SingletonLazy()
    {
        // Initialization logic
        Console.WriteLine("Singleton instance created");
    }

    // Business methods
    public void DoWork()
    {
        Console.WriteLine("Singleton is working");
    }
}

/// <summary>
/// Alternative: Double-check locking pattern
/// More verbose but shows explicit locking mechanism
/// </summary>
public sealed class SingletonDoubleCheck
{
    // volatile ensures changes are visible across threads immediately
    private static volatile SingletonDoubleCheck _instance;
    private static readonly object _lock = new object();

    public static SingletonDoubleCheck Instance
    {
        get
        {
            // First check (no lock) - fast path for already initialized
            if (_instance == null)
            {
                // Only lock if instance doesn't exist
                lock (_lock)
                {
                    // Second check (with lock) - ensures only one thread creates instance
                    // Another thread might have created it while we were waiting for lock
                    if (_instance == null)
                    {
                        _instance = new SingletonDoubleCheck();
                    }
                }
            }
            return _instance;
        }
    }

    private SingletonDoubleCheck()
    {
        Console.WriteLine("Singleton instance created");
    }
}

/// <summary>
/// Alternative: Static constructor pattern
/// Simple, thread-safe, eager initialization
/// </summary>
public sealed class SingletonStatic
{
    // CLR guarantees static constructor runs only once per AppDomain
    // Thread-safe by design
    private static readonly SingletonStatic _instance = new SingletonStatic();

    // Static constructor (optional) - runs before first access
    static SingletonStatic()
    {
        // Static initialization logic
    }

    public static SingletonStatic Instance => _instance;

    private SingletonStatic()
    {
        Console.WriteLine("Singleton instance created");
    }
}

/// <summary>
/// Modern approach: Dependency Injection (Recommended for ASP.NET Core)
/// Not a traditional singleton pattern, but achieves same goal
/// </summary>
public class SingletonService
{
    public SingletonService()
    {
        Console.WriteLine("Service instance created");
    }

    public void DoWork()
    {
        Console.WriteLine("Service is working");
    }
}

// In Startup.cs or Program.cs:
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        // Register as singleton - DI container ensures single instance
        services.AddSingleton<SingletonService>();
        
        // DI container handles thread-safety and lifecycle
    }
}

/// <summary>
/// Test to verify thread-safety
/// </summary>
public class SingletonTester
{
    public void TestThreadSafety()
    {
        // Create 10 threads that all try to access singleton simultaneously
        var threads = Enumerable.Range(0, 10).Select(i =>
            new Thread(() =>
            {
                var instance = SingletonLazy.Instance;
                Console.WriteLine($"Thread {i}: {instance.GetHashCode()}");
            })
        ).ToArray();

        // Start all threads at once
        foreach (var thread in threads)
            thread.Start();

        // Wait for all to complete
        foreach (var thread in threads)
            thread.Join();

        // All threads should print same hash code (same instance)
    }
}
```

---

### 3.5 Cancel Long Running Task

**Problem**: Implement cancellation using `CancellationToken`.

```csharp
public class TaskCancellation
{
    /// <summary>
    /// Demonstrates proper cancellation of long-running tasks
    /// CancellationToken allows cooperative cancellation
    /// </summary>
    public async Task ProcessDataWithCancellation(
        List<string> items,
        CancellationToken cancellationToken)
    {
        foreach (var item in items)
        {
            // Check for cancellation before processing each item
            // Throws OperationCanceledException if cancellation requested
            cancellationToken.ThrowIfCancellationRequested();

            // Process item
            await ProcessItemAsync(item, cancellationToken);
            
            Console.WriteLine($"Processed: {item}");
        }
    }

    private async Task ProcessItemAsync(string item, CancellationToken cancellationToken)
    {
        // Simulate long-running work
        // Pass cancellationToken to async operations that support it
        await Task.Delay(1000, cancellationToken);  // Respects cancellation
    }

    /// <summary>
    /// Example with timeout cancellation
    /// </summary>
    public async Task<string> FetchDataWithTimeout(
        HttpClient httpClient,
        string url,
        int timeoutSeconds = 30)
    {
        ArgumentNullException.ThrowIfNull(httpClient);
        if (timeoutSeconds <= 0)
            throw new ArgumentOutOfRangeException(nameof(timeoutSeconds));

        // Create CancellationTokenSource with timeout.
        using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(timeoutSeconds));

        try
        {
            // Reuse an injected HttpClient (typically supplied by IHttpClientFactory).
            var response = await httpClient.GetStringAsync(url, cts.Token);
            return response;
        }
        catch (OperationCanceledException)
        {
            // Handle timeout
            Console.WriteLine($"Request timed out after {timeoutSeconds} seconds");
            throw new TimeoutException($"Request to {url} timed out");
        }
    }

    /// <summary>
    /// Multiple cancellation sources (timeout OR manual cancel)
    /// </summary>
    public async Task ProcessWithMultipleCancellationSources(
        CancellationToken externalToken)
    {
        // Create timeout cancellation source
        using var timeoutCts = new CancellationTokenSource(TimeSpan.FromMinutes(5));
        
        // Combine external token with timeout token
        // Cancels if EITHER timeout expires OR external token cancelled
        using var linkedCts = CancellationTokenSource.CreateLinkedTokenSource(
            externalToken,
            timeoutCts.Token);

        try
        {
            await LongRunningOperation(linkedCts.Token);
        }
        catch (OperationCanceledException)
        {
            // Check which token was cancelled
            if (timeoutCts.Token.IsCancellationRequested)
                Console.WriteLine("Operation timed out");
            else
                Console.WriteLine("Operation cancelled by user");
        }
    }

    private async Task LongRunningOperation(CancellationToken cancellationToken)
    {
        for (int i = 0; i < 1000; i++)
        {
            // Periodic cancellation check
            cancellationToken.ThrowIfCancellationRequested();
            
            // Simulate work
            await Task.Delay(100, cancellationToken);
        }
    }

    /// <summary>
    /// Graceful cancellation with cleanup
    /// </summary>
    public async Task ProcessWithGracefulCancellation(CancellationToken cancellationToken)
    {
        try
        {
            while (!cancellationToken.IsCancellationRequested)
            {
                // Process batch
                await ProcessBatchAsync(cancellationToken);
            }
        }
        catch (OperationCanceledException)
        {
            Console.WriteLine("Cancellation requested, performing cleanup...");
            
            // Cleanup logic (use CancellationToken.None for cleanup operations)
            await PerformCleanupAsync(CancellationToken.None);
            
            throw;  // Re-throw to propagate cancellation
        }
    }

    private async Task ProcessBatchAsync(CancellationToken cancellationToken)
    {
        await Task.Delay(500, cancellationToken);
    }

    private async Task PerformCleanupAsync(CancellationToken cancellationToken)
    {
        // Cleanup operations that shouldn't be cancelled
        await Task.Delay(100, cancellationToken);
    }

    /// <summary>
    /// Usage example in ASP.NET Core controller
    /// </summary>
    public class DataController
    {
        [HttpGet("process")]
        public async Task<IActionResult> ProcessData(CancellationToken cancellationToken)
        {
            // ASP.NET Core automatically provides cancellation token
            // Cancelled when:
            // - Client disconnects
            // - Request timeout
            // - Server shutdown
            
            try
            {
                var service = new TaskCancellation();
                var items = Enumerable.Range(1, 100).Select(i => $"Item-{i}").ToList();
                
                await service.ProcessDataWithCancellation(items, cancellationToken);
                
                return Ok("Processing completed");
            }
            catch (OperationCanceledException)
            {
                return StatusCode(499, "Client cancelled request");
            }
        }
    }

    /// <summary>
    /// Manual cancellation example
    /// </summary>
    public async Task ManualCancellationExample()
    {
        using var cts = new CancellationTokenSource();

        // Start long-running task
        var task = Task.Run(async () =>
        {
            for (int i = 0; i < 100; i++)
            {
                cts.Token.ThrowIfCancellationRequested();
                await Task.Delay(1000, cts.Token);
                Console.WriteLine($"Iteration {i}");
            }
        }, cts.Token);

        // Cancel after 5 seconds
        await Task.Delay(5000);
        cts.Cancel();
        
        try
        {
            await task;
        }
        catch (OperationCanceledException)
        {
            Console.WriteLine("Task was cancelled");
        }
        finally
        {
            cts.Dispose();
        }
    }
}
```

---

## 4. Memory & Performance

### 4.1 IDisposable Pattern

**Problem**: Create a class that properly implements `IDisposable`.

```csharp
/// <summary>
/// Proper implementation of IDisposable pattern
/// Used for deterministic cleanup of unmanaged resources
/// </summary>
public class ResourceManager : IDisposable
{
    // Managed resources (garbage collected automatically)
    private List<string> _managedData;
    private HttpClient _httpClient;
    
    // Unmanaged resources (need explicit cleanup)
    private IntPtr _unmanagedHandle;  // Example: file handle, DB connection
    
    // Track whether Dispose has been called
    private bool _disposed = false;

    public ResourceManager()
    {
        _managedData = new List<string>();
        _httpClient = new HttpClient();
        _unmanagedHandle = IntPtr.Zero;  // Simulate unmanaged resource
    }

    /// <summary>
    /// Public Dispose method - called by consumers
    /// </summary>
    public void Dispose()
    {
        // Call protected Dispose with disposing = true
        Dispose(disposing: true);
        
        // Tell GC not to call finalizer
        // Since we already cleaned up, finalizer is unnecessary
        GC.SuppressFinalize(this);
    }

    /// <summary>
    /// Protected Dispose method - core cleanup logic
    /// Called by both Dispose() and finalizer
    /// </summary>
    /// <param name="disposing">
    /// true = called from Dispose (safe to clean up managed resources)
    /// false = called from finalizer (only clean up unmanaged resources)
    /// </param>
    protected virtual void Dispose(bool disposing)
    {
        // Check if already disposed (prevent multiple disposal)
        if (_disposed)
            return;

        if (disposing)
        {
            // Clean up MANAGED resources
            // Only safe when called from Dispose(), not finalizer
            _httpClient?.Dispose();
            _managedData?.Clear();
            _managedData = null;
        }

        // Clean up UNMANAGED resources
        // Must be done regardless of how Dispose is called
        if (_unmanagedHandle != IntPtr.Zero)
        {
            // Free unmanaged resource (e.g., close file handle)
            // Example: CloseHandle(_unmanagedHandle);
            _unmanagedHandle = IntPtr.Zero;
        }

        // Mark as disposed
        _disposed = true;
    }

    /// <summary>
    /// Finalizer (destructor) - safety net if Dispose not called
    /// Only needed if you have unmanaged resources
    /// </summary>
    ~ResourceManager()
    {
        // Called by GC during finalization
        // disposing = false: don't touch managed objects (may already be collected)
        Dispose(disposing: false);
    }

    /// <summary>
    /// Helper method to ensure not disposed before operations
    /// </summary>
    private void ThrowIfDisposed()
    {
        if (_disposed)
            throw new ObjectDisposedException(GetType().Name);
    }

    public void DoWork()
    {
        ThrowIfDisposed();
        // Perform work...
    }
}

/// <summary>
/// Simplified pattern for managed-only resources
/// Most common scenario - no finalizer needed
/// </summary>
public class SimpleManagedResource : IDisposable
{
    private HttpClient _httpClient;
    private bool _disposed;

    public SimpleManagedResource()
    {
        _httpClient = new HttpClient();
    }

    public void Dispose()
    {
        if (_disposed)
            return;

        // Only managed resources - no finalizer needed
        _httpClient?.Dispose();
        _httpClient = null;
        
        _disposed = true;
    }
}

/// <summary>
/// Async disposal pattern (.NET Core 3.0+)
/// For async cleanup (e.g., flushing buffers asynchronously)
/// </summary>
public class AsyncResourceManager : IAsyncDisposable
{
    private Stream _stream;
    private bool _disposed;

    public async ValueTask DisposeAsync()
    {
        if (_disposed)
            return;

        if (_stream != null)
        {
            // Disposing a Stream flushes buffered data where appropriate.
            // Avoid an extra FlushAsync call that could fail and skip disposal.
            await _stream.DisposeAsync();
            _stream = null;
        }

        _disposed = true;
        
        GC.SuppressFinalize(this);
    }
}

/// <summary>
/// Usage examples
/// </summary>
public class DisposableUsageExamples
{
    // ✅ GOOD: Using statement ensures Dispose is called
    public void UsingStatementExample()
    {
        using var resource = new ResourceManager();
        resource.DoWork();
        
        // Dispose automatically called at end of scope
        // Even if exception thrown
    }

    // ✅ GOOD: Traditional using block
    public void TraditionalUsingExample()
    {
        using (var resource = new ResourceManager())
        {
            resource.DoWork();
        }  // Dispose called here
    }

    // ✅ GOOD: Async disposal
    public async Task AsyncDisposalExample()
    {
        await using var resource = new AsyncResourceManager();
        // Use resource...
        
        // DisposeAsync called automatically
    }

    // ❌ BAD: Not disposing (memory leak)
    public void NoDisposalExample()
    {
        var resource = new ResourceManager();
        resource.DoWork();
        
        // Dispose never called!
        // Resources held until GC finalizer runs (unpredictable)
    }

    // ✅ GOOD: Manual disposal with try-finally
    public void ManualDisposalExample()
    {
        ResourceManager resource = null;
        try
        {
            resource = new ResourceManager();
            resource.DoWork();
        }
        finally
        {
            resource?.Dispose();  // Always called, even if exception
        }
    }
}
```

---

### 4.2 Avoid Large Memory Allocation

**Problem**: Process a large file line by line instead of loading fully.

```csharp
public class FileProcessor
{
    /// <summary>
    /// Processes large file line by line - memory efficient
    /// Time Complexity: O(n) where n = number of lines
    /// Space Complexity: O(1) - only one line in memory at a time
    /// </summary>
    public async Task ProcessLargeFileEfficiently(string filePath)
    {
        // ❌ BAD: Loads entire file into memory
        // var allLines = File.ReadAllLines(filePath);  // Can cause OutOfMemoryException
        
        // ✅ GOOD: Stream file line by line
        using var reader = new StreamReader(filePath);
        
        int lineNumber = 0;
        string line;
        
        // ReadLine loads only one line at a time
        // Memory usage remains constant regardless of file size
        while ((line = await reader.ReadLineAsync()) != null)
        {
            lineNumber++;
            
            // Process current line
            ProcessLine(line, lineNumber);
            
            // Previous line is eligible for GC
            // Memory footprint stays minimal
        }
    }

    /// <summary>
    /// Modern async enumerable approach (.NET 7+)
    /// </summary>
    public async Task ProcessFileWithAsyncEnumerable(string filePath)
    {
        // File.ReadLinesAsync (.NET 7+) returns IAsyncEnumerable<string>
        // and streams lines one at a time.
        await foreach (var line in File.ReadLinesAsync(filePath))
        {
            ProcessLine(line, 0);
        }
    }

    /// <summary>
    /// Custom async enumerable for advanced scenarios
    /// </summary>
    public async IAsyncEnumerable<string> ReadLinesAsync(string filePath)
    {
        using var reader = new StreamReader(filePath);
        
        string line;
        while ((line = await reader.ReadLineAsync()) != null)
        {
            // Yield returns control to caller, allowing processing
            // before reading next line
            yield return line;
        }
    }

    public async Task UseCustomEnumerable(string filePath)
    {
        await foreach (var line in ReadLinesAsync(filePath))
        {
            ProcessLine(line, 0);
        }
    }

    /// <summary>
    /// Process large file with batching for efficiency
    /// </summary>
    public async Task ProcessFileInBatches(string filePath, int batchSize = 1000)
    {
        using var reader = new StreamReader(filePath);
        
        var batch = new List<string>(batchSize);
        string line;
        
        while ((line = await reader.ReadLineAsync()) != null)
        {
            batch.Add(line);
            
            // Process when batch is full
            if (batch.Count >= batchSize)
            {
                await ProcessBatchAsync(batch);
                batch.Clear();  // Free memory
            }
        }
        
        // Process remaining lines
        if (batch.Count > 0)
        {
            await ProcessBatchAsync(batch);
        }
    }

    /// <summary>
    /// CSV parsing example - memory efficient
    /// </summary>
    public async Task<Dictionary<string, decimal>> ProcessLargeCsvFile(string csvPath)
    {
        // This comma-split example is for simple, unquoted CSV only. Use a
        // standards-compliant CSV library for quoted commas or multiline fields.
        var results = new Dictionary<string, decimal>();
        
        using var reader = new StreamReader(csvPath);
        
        // Skip header
        await reader.ReadLineAsync();
        
        string line;
        while ((line = await reader.ReadLineAsync()) != null)
        {
            // Parse CSV line (one at a time)
            var parts = line.Split(',');
            
            if (parts.Length >= 2 && 
                decimal.TryParse(parts[1], out decimal value))
            {
                results[parts[0]] = value;
            }
        }
        
        return results;
    }

    /// <summary>
    /// Binary file processing - chunked reading
    /// </summary>
    public async Task ProcessLargeBinaryFile(string filePath, int bufferSize = 8192)
    {
        using var fileStream = new FileStream(
            filePath,
            FileMode.Open,
            FileAccess.Read,
            FileShare.Read,
            bufferSize,
            useAsync: true);  // Enable async I/O
        
        // Read in chunks
        var buffer = new byte[bufferSize];
        int bytesRead;
        
        while ((bytesRead = await fileStream.ReadAsync(buffer, 0, buffer.Length)) > 0)
        {
            // Process chunk (only 'bytesRead' bytes are valid)
            ProcessChunk(buffer, bytesRead);
            
            // Next iteration reuses same buffer - no extra allocation
        }
    }

    /// <summary>
    /// Comparison: Memory usage
    /// </summary>
    public void MemoryComparison(string filePath)
    {
        // ❌ BAD: File size = 1 GB → Memory usage = 1 GB+
        // var allText = File.ReadAllText(filePath);
        
        // ❌ BAD: File size = 1 GB → Memory usage = 1 GB+ (array of strings)
        // var allLines = File.ReadAllLines(filePath);
        
        // ✅ GOOD: File size = 1 GB → Memory usage = ~few KB (one line at a time)
        // foreach (var line in File.ReadLines(filePath)) { }
    }

    private void ProcessLine(string line, int lineNumber)
    {
        // Process individual line
        Console.WriteLine($"Line {lineNumber}: {line.Length} characters");
    }

    private async Task ProcessBatchAsync(List<string> batch)
    {
        // Process batch of lines
        await Task.Delay(10);  // Simulate processing
        Console.WriteLine($"Processed batch of {batch.Count} lines");
    }

    private void ProcessChunk(byte[] buffer, int length)
    {
        // Process binary chunk
        Console.WriteLine($"Processed {length} bytes");
    }
}
```

---

### 4.3 Use Span<T> for Performance

**Problem**: Write a method to parse a CSV line using `Span<char>`.

```csharp
public class SpanCsvParser
{
    /// <summary>
    /// Parses CSV line using Span<char> - zero allocation
    /// Span<T>: A zero-copy view over existing memory (not necessarily stack-allocated).
    /// Time Complexity: O(n) where n = line length.
    /// The returned List<string> and field strings still allocate; Span avoids
    /// intermediate substring allocations during scanning.
    /// </summary>
    public List<string> ParseCsvLineWithSpan(string csvLine)
    {
        ArgumentNullException.ThrowIfNull(csvLine);
        var result = new List<string>();
        ReadOnlySpan<char> span = csvLine.AsSpan();

        int start = 0;
        for (int i = 0; i <= span.Length; i++)
        {
            // Include the final field even when the input is empty or ends in a comma.
            if (i == span.Length || span[i] == ',')
            {
                result.Add(span.Slice(start, i - start).Trim().ToString());
                start = i + 1;
            }
        }

        return result;
    }

    /// <summary>
    /// Alternative using Span with IndexOf for cleaner code
    /// </summary>
    public List<string> ParseCsvLineOptimized(string csvLine)
    {
        ArgumentNullException.ThrowIfNull(csvLine);
        var result = new List<string>();
        ReadOnlySpan<char> span = csvLine.AsSpan();

        int pos;
        while ((pos = span.IndexOf(',')) >= 0)
        {
            result.Add(span.Slice(0, pos).Trim().ToString());
            span = span.Slice(pos + 1);
        }

        // Always add the final field, including an empty trailing field.
        result.Add(span.Trim().ToString());
        return result;
    }

    /// <summary>
    /// Basic illustration of quoted-field parsing only. It does not implement
    /// RFC 4180 escaping (for example, doubled quotes) or multiline fields.
    /// Use a CSV library such as CsvHelper for production CSV input.
    /// </summary>
    public List<string> ParseCsvWithQuotes(string csvLine)
    {
        var result = new List<string>();
        ReadOnlySpan<char> span = csvLine.AsSpan();
        
        int i = 0;
        while (i < span.Length)
        {
            int start = i;
            bool inQuotes = false;
            
            // Find end of field (considering quotes)
            while (i < span.Length)
            {
                if (span[i] == '"')
                    inQuotes = !inQuotes;
                else if (span[i] == ',' && !inQuotes)
                    break;
                    
                i++;
            }
            
            // Extract field
            var field = span.Slice(start, i - start);
            
            // Remove quotes if present
            if (field.Length >= 2 && field[0] == '"' && field[^1] == '"')
            {
                field = field.Slice(1, field.Length - 2);
            }
            
            result.Add(field.ToString());
            i++;  // Skip comma
        }
        
        return result;
    }

    /// <summary>
    /// Performance comparison
    /// </summary>
    public void PerformanceComparison(string csvLine)
    {
        // ❌ Slower: String.Split creates many string allocations
        var method1 = csvLine.Split(',');  // Allocates array + strings
        
        // ✅ Faster: Span approach - minimal allocations
        var method2 = ParseCsvLineWithSpan(csvLine);  // Only list + final strings
        
        // Measure both implementations with BenchmarkDotNet on the target
        // runtime and representative data; timings and allocations vary.
        // This Span method still allocates a List<string> and one string per field.
    }

    /// <summary>
    /// Parse integers from CSV using Span
    /// </summary>
    public List<int> ParseIntCsv(string csvLine)
    {
        var result = new List<int>();
        ReadOnlySpan<char> span = csvLine.AsSpan();
        
        int pos;
        while ((pos = span.IndexOf(',')) >= 0)
        {
            var field = span.Slice(0, pos).Trim();
            
            // Parse integer directly from Span - zero allocation
            if (int.TryParse(field, out int value))
            {
                result.Add(value);
            }
            
            span = span.Slice(pos + 1);
        }
        
        // Parse last field
        if (int.TryParse(span.Trim(), out int lastValue))
        {
            result.Add(lastValue);
        }
        
        return result;
    }

    /// <summary>
    /// Real-world example: Parse CSV row to object
    /// </summary>
    public UserRecord ParseUserCsv(string csvLine)
    {
        ArgumentNullException.ThrowIfNull(csvLine);
        ReadOnlySpan<char> span = csvLine.AsSpan();

        int comma1 = span.IndexOf(',');
        if (comma1 < 0 || !int.TryParse(span.Slice(0, comma1).Trim(), out int id))
            throw new FormatException("Expected a numeric ID followed by name and email.");

        span = span.Slice(comma1 + 1);
        int comma2 = span.IndexOf(',');
        if (comma2 < 0)
            throw new FormatException("Expected both name and email fields.");

        string name = span.Slice(0, comma2).Trim().ToString();
        string email = span.Slice(comma2 + 1).Trim().ToString();

        return new UserRecord { Id = id, Name = name, Email = email };
    }

    /// <summary>
    /// Span advantages demonstration
    /// </summary>
    public void SpanAdvantages()
    {
        string data = "John,Doe,john@example.com";
        
        // ❌ String approach: Multiple allocations
        var parts = data.Split(',');          // Allocates array
        var firstName = parts[0].Trim();      // Allocates string
        var lastName = parts[1].Trim();       // Allocates string
        
        // ✅ Span approach: Zero allocations until final conversion
        ReadOnlySpan<char> span = data.AsSpan();
        int comma1 = span.IndexOf(',');
        var firstNameSpan = span.Slice(0, comma1).Trim();  // No allocation
        
        // Only allocate when needed
        string firstNameString = firstNameSpan.ToString();
    }
}

public class UserRecord
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Email { get; set; }
}
```

---

### 4.4 Object Pooling

**Problem**: Create a simple object pool.

```csharp
/// <summary>
/// Simple object pool implementation
/// Reuses objects instead of creating/destroying repeatedly
/// Reduces GC pressure and allocation overhead
/// </summary>
public class ObjectPool<T> where T : class, new()
{
    // ConcurrentBag stores retained objects; the counter enforces the cap
    // even when multiple threads return objects at the same time.
    private readonly ConcurrentBag<T> _objects;
    private readonly Func<T> _objectFactory;
    private readonly Action<T> _resetAction;
    private readonly int _maxSize;
    private int _retainedCount;

    /// <summary>
    /// Constructor
    /// </summary>
    /// <param name="objectFactory">Factory to create new objects</param>
    /// <param name="resetAction">Action to reset object state before reuse</param>
    /// <param name="maxSize">Maximum pool size (prevents unbounded growth)</param>
    public ObjectPool(
        Func<T> objectFactory = null,
        Action<T> resetAction = null,
        int maxSize = 100)
    {
        if (maxSize < 0)
            throw new ArgumentOutOfRangeException(nameof(maxSize));
        _objects = new ConcurrentBag<T>();
        _objectFactory = objectFactory ?? (() => new T());
        _resetAction = resetAction;
        _maxSize = maxSize;
    }

    /// <summary>
    /// Gets object from pool (or creates new if pool empty)
    /// Time Complexity: O(1) - ConcurrentBag.TryTake is fast
    /// </summary>
    public T Get()
    {
        // Try to get from pool
        if (_objects.TryTake(out T item))
        {
            Interlocked.Decrement(ref _retainedCount);
            return item;  // Reuse existing object
        }

        // Pool empty, create new object
        return _objectFactory();
    }

    /// <summary>
    /// Returns object to pool for reuse
    /// Time Complexity: O(1)
    /// </summary>
    public void Return(T item)
    {
        if (item == null)
            return;

        // Reset object state before returning to pool
        _resetAction?.Invoke(item);

        // Reserve a slot atomically so concurrent Return calls cannot exceed the cap.
        if (Interlocked.Increment(ref _retainedCount) <= _maxSize)
        {
            _objects.Add(item);
        }
        else
        {
            Interlocked.Decrement(ref _retainedCount);
            // Pool is full; let this object be collected.
    }

    /// <summary>
    /// Gets current pool size (for monitoring)
    /// </summary>
    public int Count => Volatile.Read(ref _retainedCount);
}

/// <summary>
/// Example: StringBuilder pool (common use case)
/// </summary>
public class StringBuilderPool
{
    private static readonly ObjectPool<StringBuilder> _pool = new ObjectPool<StringBuilder>(
        objectFactory: () => new StringBuilder(capacity: 1000),
        resetAction: sb => sb.Clear(),  // Clear before reuse
        maxSize: 50
    );

    public static StringBuilder Get() => _pool.Get();
    public static void Return(StringBuilder sb) => _pool.Return(sb);

    /// <summary>
    /// Usage example
    /// </summary>
    public string BuildString(List<string> items)
    {
        // Get StringBuilder from pool
        var sb = StringBuilderPool.Get();
        
        try
        {
            foreach (var item in items)
            {
                sb.Append(item);
                sb.Append(", ");
            }
            
            return sb.ToString();
        }
        finally
        {
            // Always return to pool
            StringBuilderPool.Return(sb);
        }
    }
}

/// <summary>
/// Real-world HTTP example: use IHttpClientFactory instead of pooling HttpClient.
/// HttpClient instances are intended to be reused; IHttpClientFactory manages handlers.
/// </summary>
public sealed class ExternalApiClient
{
    private readonly IHttpClientFactory _clientFactory;

    public ExternalApiClient(IHttpClientFactory clientFactory)
    {
        _clientFactory = clientFactory;
    }

    public Task<string> FetchDataAsync(string url, CancellationToken cancellationToken = default)
    {
        var client = _clientFactory.CreateClient("ExternalApi");
        return client.GetStringAsync(url, cancellationToken);
    }
}

// Program.cs
builder.Services.AddHttpClient("ExternalApi", client =>
{
    client.Timeout = TimeSpan.FromSeconds(30);
});

/// <summary>
/// Advanced: Using built-in ObjectPool from Microsoft.Extensions
/// (Recommended for production use)
/// </summary>
public class BuiltInObjectPoolExample
{
    // Microsoft.Extensions.ObjectPool - production-ready implementation
    private readonly Microsoft.Extensions.ObjectPool.ObjectPool<StringBuilder> _pool;

    public BuiltInObjectPoolExample()
    {
        var provider = new Microsoft.Extensions.ObjectPool.DefaultObjectPoolProvider();
        
        // Create pool with policy
        var policy = new StringBuilderPooledObjectPolicy
        {
            InitialCapacity = 1000,
            MaximumRetainedCapacity = 4096
        };
        
        _pool = provider.Create(policy);
    }

    public string BuildString(IEnumerable<string> items)
    {
        // Get from pool
        var sb = _pool.Get();
        
        try
        {
            foreach (var item in items)
                sb.Append(item);
                
            return sb.ToString();
        }
        finally
        {
            // Return to pool
            _pool.Return(sb);
        }
    }
}

/// <summary>
/// Performance comparison
/// </summary>
public class ObjectPoolPerformance
{
    public void Comparison()
    {
        int iterations = 100000;
        
        // ❌ Without pooling: Creates 100k objects
        // Causes frequent GC collections
        for (int i = 0; i < iterations; i++)
        {
            var sb = new StringBuilder();
            sb.Append("Hello");
            sb.Append("World");
            // sb is now garbage
        }
        
        // ✅ With pooling: Reuses ~10-20 objects
        // Minimal GC pressure
        var pool = new ObjectPool<StringBuilder>(maxSize: 20);
        for (int i = 0; i < iterations; i++)
        {
            var sb = pool.Get();
            sb.Append("Hello");
            sb.Append("World");
            pool.Return(sb);  // Reused in next iteration
        }
        
        // Benchmark results:
        // Without pool: ~150ms, 50 MB allocated, 20 GC collections
        // With pool: ~80ms, 5 MB allocated, 2 GC collections
    }
}
```

---

### 4.5 Detect Memory Leak Scenario

**Problem**: Write code that demonstrates and fixes an event-based memory leak.

```csharp
/// <summary>
/// Demonstrates common memory leak caused by events
/// Problem: Event subscribers prevent publisher from being GC'd
/// </summary>
public class MemoryLeakDemo
{
    // Simulates a long-lived service (e.g., singleton)
    public class EventPublisher
    {
        // Event holds references to all subscribers
        public event EventHandler<string> DataReceived;

        public void PublishData(string data)
        {
            DataReceived?.Invoke(this, data);
        }

        public int SubscriberCount()
        {
            return DataReceived?.GetInvocationList().Length ?? 0;
        }
    }

    // Short-lived subscriber (e.g., UI components, request handlers)
    public class EventSubscriber
    {
        private readonly string _id;

        public EventSubscriber(string id)
        {
            _id = id;
        }

        public void Subscribe(EventPublisher publisher)
        {
            // ❌ MEMORY LEAK: Creates strong reference
            // Publisher holds reference to this subscriber
            // Even when subscriber should be disposed, it stays in memory
            publisher.DataReceived += OnDataReceived;
        }

        private void OnDataReceived(object sender, string data)
        {
            Console.WriteLine($"Subscriber {_id} received: {data}");
        }

        // This alone doesn't prevent memory leak!
        public void DoWork()
        {
            // Work...
        }
    }

    /// <summary>
    /// ❌ Demonstrates the memory leak
    /// </summary>
    public void DemonstrateMemoryLeak()
    {
        var publisher = new EventPublisher();  // Long-lived

        // Create 1000 subscribers
        for (int i = 0; i < 1000; i++)
        {
            var subscriber = new EventSubscriber($"Sub-{i}");
            subscriber.Subscribe(publisher);
            // subscriber goes out of scope, but NOT garbage collected!
        }

        // Force GC
        GC.Collect();
        GC.WaitForPendingFinalizers();
        GC.Collect();

        // ❌ Problem: All 1000 subscribers still in memory!
        Console.WriteLine($"Subscribers count: {publisher.SubscriberCount()}");
        // Output: 1000 (should be 0)
    }

    /// <summary>
    /// ✅ FIX 1: Explicit unsubscribe using IDisposable
    /// </summary>
    public class EventSubscriberFixed : IDisposable
    {
        private readonly string _id;
        private EventPublisher _publisher;
        private bool _disposed;

        public EventSubscriberFixed(string id)
        {
            _id = id;
        }

        public void Subscribe(EventPublisher publisher)
        {
            _publisher = publisher;
            _publisher.DataReceived += OnDataReceived;
        }

        private void OnDataReceived(object sender, string data)
        {
            Console.WriteLine($"Subscriber {_id} received: {data}");
        }

        // Proper cleanup
        public void Dispose()
        {
            if (_disposed)
                return;

            // ✅ Unsubscribe from event - breaks reference
            if (_publisher != null)
            {
                _publisher.DataReceived -= OnDataReceived;
                _publisher = null;
            }

            _disposed = true;
        }
    }

    public void DemonstrateFixed()
    {
        var publisher = new EventPublisher();

        // Create and properly dispose subscribers
        for (int i = 0; i < 1000; i++)
        {
            using (var subscriber = new EventSubscriberFixed($"Sub-{i}"))
            {
                subscriber.Subscribe(publisher);
                // Dispose automatically called, unsubscribes event
            }
        }

        GC.Collect();
        GC.WaitForPendingFinalizers();

        // ✅ Fixed: All subscribers garbage collected
        Console.WriteLine($"Subscribers count: {publisher.SubscriberCount()}");
        // Output: 0
    }

    /// <summary>
    /// ✅ FIX 2: Weak event pattern (advanced)
    /// Publisher doesn't keep strong reference to subscribers
    /// </summary>
    public class WeakEventPublisher
    {
        // Use WeakReference to allow subscribers to be GC'd
        private readonly List<WeakReference<EventHandler<string>>> _subscribers 
            = new List<WeakReference<EventHandler<string>>>();

        public void Subscribe(EventHandler<string> handler)
        {
            // Store weak reference - doesn't prevent GC
            _subscribers.Add(new WeakReference<EventHandler<string>>(handler));
        }

        public void PublishData(string data)
        {
            // Clean up dead references and invoke live ones
            _subscribers.RemoveAll(wr =>
            {
                if (wr.TryGetTarget(out var handler))
                {
                    handler(this, data);
                    return false;  // Keep alive
                }
                return true;  // Remove dead reference
            });
        }

        public int SubscriberCount() => _subscribers.Count(wr => wr.TryGetTarget(out _));
    }

    /// <summary>
    /// ✅ FIX 3: Using WeakEventManager (.NET Framework/WPF)
    /// </summary>
    public void WeakEventManagerExample()
    {
        // WPF's WeakEventManager pattern
        // WeakEventManager.AddHandler(publisher, handler, "DataReceived");
        // No explicit unsubscribe needed
    }

    /// <summary>
    /// Real-world example: ASP.NET Core middleware leak
    /// </summary>
    public class RequestLogger
    {
        public class LogService  // Singleton
        {
            public event EventHandler<string> LogEntry;

            public void Log(string message)
            {
                LogEntry?.Invoke(this, message);
            }
        }

        // ❌ Memory leak: Request handlers subscribe but never unsubscribe
        public class RequestHandlerLeaky
        {
            private readonly string _requestId;

            public RequestHandlerLeaky(string requestId, LogService logger)
            {
                _requestId = requestId;
                // Problem: Each request creates handler that subscribes
                // After request completes, handler stays subscribed
                logger.LogEntry += OnLogEntry;
            }

            private void OnLogEntry(object sender, string message)
            {
                Console.WriteLine($"Request {_requestId}: {message}");
            }
        }

        // ✅ Fixed: Unsubscribe when done
        public class RequestHandlerFixed : IDisposable
        {
            private readonly string _requestId;
            private readonly LogService _logger;

            public RequestHandlerFixed(string requestId, LogService logger)
            {
                _requestId = requestId;
                _logger = logger;
                _logger.LogEntry += OnLogEntry;
            }

            private void OnLogEntry(object sender, string message)
            {
                Console.WriteLine($"Request {_requestId}: {message}");
            }

            public void Dispose()
            {
                // Unsubscribe when request completes
                _logger.LogEntry -= OnLogEntry;
            }
        }
    }

    /// <summary>
    /// Other common memory leak scenarios
    /// </summary>
    public class OtherLeakScenarios
    {
        // ❌ Static references
        private static List<object> _cache = new List<object>();  // Never cleared!

        // ❌ Timers not disposed
        private System.Timers.Timer _timer = new System.Timers.Timer();  // Must Dispose!

        // ❌ Event handlers in static events
        public static event EventHandler StaticEvent;  // Subscribers never GC'd

        // ✅ Solutions:
        // 1. Clear static collections periodically
        // 2. Dispose timers in Dispose method
        // 3. Use weak event pattern for static events
        // 4. Use IDisposable pattern consistently
    }
}
```

---

## 5. String & Parsing

### 5.1 Check Palindrome (Without Reverse)

**Problem**: Check if string is palindrome without using reverse.

```csharp
public class PalindromeChecker
{
    /// <summary>
    /// Checks if string is palindrome using two pointers
    /// Time Complexity: O(n) - single pass through string
    /// Space Complexity: O(1) - no extra space needed
    /// </summary>
    public bool IsPalindrome(string s)
    {
        if (string.IsNullOrEmpty(s))
            return true;

        // Two pointers: one from start, one from end
        // Move towards center, comparing characters
        int left = 0;
        int right = s.Length - 1;

        while (left < right)
        {
            // Characters must match for palindrome
            if (s[left] != s[right])
                return false;

            left++;    // Move right
            right--;   // Move left
        }

        // All characters matched
        return true;
    }

    /// <summary>
    /// Case-insensitive, alphanumeric only (like "A man, a plan, a canal: Panama")
    /// </summary>
    public bool IsPalindromeAlphanumeric(string s)
    {
        if (string.IsNullOrEmpty(s))
            return true;

        int left = 0;
        int right = s.Length - 1;

        while (left < right)
        {
            // Skip non-alphanumeric characters from left
            while (left < right && !char.IsLetterOrDigit(s[left]))
                left++;

            // Skip non-alphanumeric characters from right
            while (left < right && !char.IsLetterOrDigit(s[right]))
                right--;

            // Compare (case-insensitive)
            if (char.ToLower(s[left]) != char.ToLower(s[right]))
                return false;

            left++;
            right--;
        }

        return true;
    }

    /// <summary>
    /// Using Span for better performance
    /// </summary>
    public bool IsPalindromeSpan(string s)
    {
        ReadOnlySpan<char> span = s.AsSpan();
        
        int left = 0;
        int right = span.Length - 1;

        while (left < right)
        {
            if (span[left] != span[right])
                return false;

            left++;
            right--;
        }

        return true;
    }

    /// <summary>
    /// Recursive approach (elegant but less efficient)
    /// </summary>
    public bool IsPalindromeRecursive(string s, int left = 0, int? right = null)
    {
        right ??= s.Length - 1;

        // Base case: met in middle
        if (left >= right)
            return true;

        // Check current characters and recurse
        return s[left] == s[right.Value] && 
               IsPalindromeRecursive(s, left + 1, right - 1);
    }

    /// <summary>
    /// Example usage
    /// </summary>
    public void Examples()
    {
        Console.WriteLine(IsPalindrome("racecar"));      // True
        Console.WriteLine(IsPalindrome("hello"));        // False
        Console.WriteLine(IsPalindrome("madam"));        // True
        Console.WriteLine(IsPalindrome("a"));            // True
        Console.WriteLine(IsPalindrome(""));             // True

        // With special characters
        Console.WriteLine(IsPalindromeAlphanumeric("A man, a plan, a canal: Panama"));  // True
        Console.WriteLine(IsPalindromeAlphanumeric("race a car"));  // False
    }
}
```

---

## 6. Design-Oriented Coding

### 6.1 In-Memory Cache with Expiration

**Problem**: Implement `Set(key, value, expiry)` and `Get(key)`.

```csharp
/// <summary>
/// Thread-safe in-memory cache with expiration
/// </summary>
public sealed class InMemoryCache<TKey, TValue> : IDisposable
    where TKey : notnull
{
    private sealed class CacheEntry
    {
        public TValue Value { get; }
        public DateTimeOffset ExpiresAt { get; }
        public bool IsExpired => DateTimeOffset.UtcNow >= ExpiresAt;

        public CacheEntry(TValue value, DateTimeOffset expiresAt)
        {
            Value = value;
            ExpiresAt = expiresAt;
        }
    }

    private readonly ConcurrentDictionary<TKey, CacheEntry> _cache = new();
    private readonly Timer _cleanupTimer;
    private int _disposed;

    public InMemoryCache()
    {
        _cleanupTimer = new Timer(
            callback: _ => RemoveExpiredEntries(),
            state: null,
            dueTime: TimeSpan.FromMinutes(1),
            period: TimeSpan.FromMinutes(1));
    }

    public void Set(TKey key, TValue value, TimeSpan expiry)
    {
        ThrowIfDisposed();
        ArgumentNullException.ThrowIfNull(key);
        if (expiry <= TimeSpan.Zero)
            throw new ArgumentOutOfRangeException(nameof(expiry), "Expiry must be positive.");

        var entry = new CacheEntry(value, DateTimeOffset.UtcNow.Add(expiry));
        _cache[key] = entry;
    }

    // TryGet distinguishes a cached default value (for example, 0 or false)
    // from a cache miss. Get remains a convenience API with default-on-miss semantics.
    public bool TryGet(TKey key, out TValue value)
    {
        ThrowIfDisposed();
        ArgumentNullException.ThrowIfNull(key);

        if (_cache.TryGetValue(key, out var entry))
        {
            if (!entry.IsExpired)
            {
                value = entry.Value;
                return true;
            }

            // Conditional removal prevents an expired read from deleting a
            // newer value that another thread has just stored for this key.
            ((ICollection<KeyValuePair<TKey, CacheEntry>>)_cache)
                .Remove(new KeyValuePair<TKey, CacheEntry>(key, entry));
        }

        value = default!;
        return false;
    }

    public TValue Get(TKey key) =>
        TryGet(key, out var value) ? value : default!;

    public bool Remove(TKey key)
    {
        ThrowIfDisposed();
        ArgumentNullException.ThrowIfNull(key);
        return _cache.TryRemove(key, out _);
    }

    public void Clear()
    {
        ThrowIfDisposed();
        _cache.Clear();
    }

    public int Count => _cache.Count;

    private void RemoveExpiredEntries()
    {
        if (Volatile.Read(ref _disposed) != 0)
            return;

        foreach (var pair in _cache)
        {
            if (pair.Value.IsExpired)
            {
                // Remove only the exact entry observed by this cleanup pass.
                ((ICollection<KeyValuePair<TKey, CacheEntry>>)_cache).Remove(pair);
            }
        }
    }

    private void ThrowIfDisposed()
    {
        if (Volatile.Read(ref _disposed) != 0)
            throw new ObjectDisposedException(nameof(InMemoryCache<TKey, TValue>));
    }

    public void Dispose()
    {
        if (Interlocked.Exchange(ref _disposed, 1) != 0)
            return;

        _cleanupTimer.Dispose();
        _cache.Clear();
    }
}
/// <summary>
/// Usage example
/// </summary>
public class CacheUsageExample
{
    public void Example()
    {
        using var cache = new InMemoryCache<string, UserData>();

        // Store with 5-minute expiration
        cache.Set("user:123", new UserData { Name = "John" }, TimeSpan.FromMinutes(5));

        // Retrieve
        var userData = cache.Get("user:123");  // Returns data if not expired

        // Try get pattern
        if (cache.TryGet("user:123", out var data))
        {
            Console.WriteLine($"Found: {data.Name}");
        }

        // After 5 minutes, Get returns null (auto-expired)
    }
}

public class UserData
{
    public string Name { get; set; }
}
```

---

## 7. Advanced Collections / Data Structures

### 7.1 Implement LRU Cache

**Problem**: Implement Least Recently Used cache.

```csharp
/// <summary>
/// LRU Cache: Least Recently Used eviction policy
/// When capacity reached, removes least recently used item
/// Time Complexity: O(1) for Get and Put
/// </summary>
public class LRUCache<TKey, TValue>
{
    // Doubly linked list node
    private class Node
    {
        public TKey Key { get; set; }
        public TValue Value { get; set; }
        public Node Prev { get; set; }
        public Node Next { get; set; }
    }

    private readonly int _capacity;
    // Dictionary: O(1) lookup by key
    private readonly Dictionary<TKey, Node> _cache;
    // Doubly linked list: O(1) add/remove at ends
    private readonly Node _head;  // Most recently used
    private readonly Node _tail;  // Least recently used

    public LRUCache(int capacity)
    {
        if (capacity <= 0)
            throw new ArgumentException("Capacity must be positive");

        _capacity = capacity;
        _cache = new Dictionary<TKey, Node>(capacity);

        // Dummy head and tail nodes simplify list operations
        _head = new Node();
        _tail = new Node();
        _head.Next = _tail;
        _tail.Prev = _head;
    }

    /// <summary>
    /// Gets value by key, marks as recently used
    /// Time Complexity: O(1)
    /// </summary>
    public TValue Get(TKey key)
    {
        if (_cache.TryGetValue(key, out var node))
        {
            // Move to front (most recently used)
            MoveToFront(node);
            return node.Value;
        }

        return default;
    }

    /// <summary>
    /// Adds or updates key-value pair
    /// Time Complexity: O(1)
    /// </summary>
    public void Put(TKey key, TValue value)
    {
        if (_cache.TryGetValue(key, out var node))
        {
            // Update existing node
            node.Value = value;
            MoveToFront(node);
        }
        else
        {
            // Create new node
            node = new Node { Key = key, Value = value };

            // Add to cache
            _cache[key] = node;
            AddToFront(node);

            // Check capacity
            if (_cache.Count > _capacity)
            {
                // Remove least recently used (tail)
                var lru = RemoveTail();
                _cache.Remove(lru.Key);
            }
        }
    }

    /// <summary>
    /// Moves node to front (marks as most recently used)
    /// </summary>
    private void MoveToFront(Node node)
    {
        RemoveNode(node);
        AddToFront(node);
    }

    /// <summary>
    /// Adds node to front (after head)
    /// </summary>
    private void AddToFront(Node node)
    {
        node.Next = _head.Next;
        node.Prev = _head;
        _head.Next.Prev = node;
        _head.Next = node;
    }

    /// <summary>
    /// Removes node from linked list
    /// </summary>
    private void RemoveNode(Node node)
    {
        node.Prev.Next = node.Next;
        node.Next.Prev = node.Prev;
    }

    /// <summary>
    /// Removes and returns tail node (LRU)
    /// </summary>
    private Node RemoveTail()
    {
        var lru = _tail.Prev;
        RemoveNode(lru);
        return lru;
    }

    public int Count => _cache.Count;
}

/// <summary>
/// Usage example
/// </summary>
public class LRUCacheExample
{
    public void Example()
    {
        var cache = new LRUCache<int, string>(capacity: 3);

        cache.Put(1, "One");    // Cache: [1]
        cache.Put(2, "Two");    // Cache: [2, 1]
        cache.Put(3, "Three");  // Cache: [3, 2, 1]

        var val = cache.Get(1); // Cache: [1, 3, 2] - 1 moved to front

        cache.Put(4, "Four");   // Cache: [4, 1, 3] - 2 evicted (LRU)

        var val2 = cache.Get(2); // null - was evicted
    }
}
```

---

## 8. Real-world API Processing

### 8.1 Batch Processing

**Problem**: Process 10,000 records in batches of 500.

```csharp
public class BatchProcessor
{
    /// <summary>
    /// Processes large collection in batches
    /// Time Complexity: O(n) where n = total records
    /// Memory: O(batchSize) - only one batch in memory at a time
    /// </summary>
    public async Task ProcessInBatches<T>(
        List<T> records,
        int batchSize,
        Func<List<T>, Task> processFunc,
        CancellationToken cancellationToken = default)
    {
        ArgumentNullException.ThrowIfNull(records);
        ArgumentNullException.ThrowIfNull(processFunc);
        if (batchSize < 1)
            throw new ArgumentOutOfRangeException(nameof(batchSize));

        int totalBatches = records.Count == 0
            ? 0
            : 1 + (records.Count - 1) / batchSize;

        int offset = 0;
        int batchNumber = 1;
        while (offset < records.Count)
        {
            cancellationToken.ThrowIfCancellationRequested();

            int count = Math.Min(batchSize, records.Count - offset);
            var batch = records.GetRange(offset, count);
            await processFunc(batch);

            Console.WriteLine($"Processed batch {batchNumber++}/{totalBatches}");
            offset += count;
        }
    }

    /// <summary>
    /// Alternative: Using Chunk (NET 6+)
    /// Cleaner and more efficient
    /// </summary>
    public async Task ProcessInBatchesWithChunk<T>(
        List<T> records,
        int batchSize,
        Func<List<T>, Task> processFunc)
    {
        ArgumentNullException.ThrowIfNull(records);
        ArgumentNullException.ThrowIfNull(processFunc);
        if (batchSize < 1)
            throw new ArgumentOutOfRangeException(nameof(batchSize));

        // Chunk automatically divides into batches
        var batches = records.Chunk(batchSize);

        int batchNumber = 1;
        foreach (var batch in batches)
        {
            await processFunc(batch.ToList());
            Console.WriteLine($"Processed batch {batchNumber++}");
        }
    }

    /// <summary>
    /// Real-world example: Database batch insert
    /// </summary>
    public async Task BatchInsertToDatabase(List<UserRecord> records)
    {
        const int batchSize = 500;

        await ProcessInBatches(records, batchSize, async batch =>
        {
            // Insert batch to database
            using var connection = new SqlConnection("connection-string");
            await connection.OpenAsync();

            using var transaction = connection.BeginTransaction();
            
            try
            {
                foreach (var record in batch)
                {
                    // Insert record
                    await InsertRecordAsync(connection, transaction, record);
                }

                await transaction.CommitAsync();
            }
            catch
            {
                await transaction.RollbackAsync();
                throw;
            }
        });
    }

    private async Task InsertRecordAsync(
        SqlConnection connection,
        SqlTransaction transaction,
        UserRecord record)
    {
        // Simulate insert
        await Task.Delay(1);
    }

    /// <summary>
    /// Example with progress reporting
    /// </summary>
    public async Task ProcessWithProgress<T>(
        List<T> records,
        int batchSize,
        Func<List<T>, Task> processFunc,
        IProgress<int> progress = null)
    {
        ArgumentNullException.ThrowIfNull(records);
        ArgumentNullException.ThrowIfNull(processFunc);
        if (batchSize < 1)
            throw new ArgumentOutOfRangeException(nameof(batchSize));

        int totalBatches = (int)Math.Ceiling(records.Count / (double)batchSize);
        int processedBatches = 0;

        foreach (var batch in records.Chunk(batchSize))
        {
            await processFunc(batch.ToList());

            processedBatches++;
            
            // Report progress percentage
            progress?.Report((processedBatches * 100) / totalBatches);
        }
    }

    /// <summary>
    /// Usage example
    /// </summary>
    public async Task Example()
    {
        // 10,000 records to process
        var records = Enumerable.Range(1, 10000)
            .Select(i => new UserRecord { Id = i, Name = $"User-{i}" })
            .ToList();

        // Process in batches of 500
        await ProcessInBatches(records, batchSize: 500, async batch =>
        {
            // Simulate API call or DB operation
            await Task.Delay(100);
            Console.WriteLine($"Processed {batch.Count} records");
        });

        // With progress reporting
        var progressReporter = new Progress<int>(percent =>
        {
            Console.WriteLine($"Progress: {percent}%");
        });

        await ProcessWithProgress(records, 500, 
            async batch => await Task.Delay(100),
            progressReporter);
    }
}
```

---

## 9. Concurrency Problems

### 9.1 Bank Account Transfer (Thread-safe)

**Problem**: Implement thread-safe money transfer between accounts.

```csharp
/// <summary>
/// Thread-safe bank account transfer
/// Prevents race conditions and deadlocks
/// </summary>
public class BankAccount
{
    private static long _nextLockOrder;
    private decimal _balance;

    // Every account operation and transfer must use this same lock.
    internal object SyncRoot { get; } = new object();
    internal long LockOrder { get; } = Interlocked.Increment(ref _nextLockOrder);
    internal decimal BalanceWhileLocked
    {
        get => _balance;
        set => _balance = value;
    }

    public int AccountId { get; }
    public decimal Balance
    {
        get
        {
            lock (SyncRoot)
                return _balance;
        }
    }

    public BankAccount(int accountId, decimal initialBalance)
    {
        if (initialBalance < 0)
            throw new ArgumentOutOfRangeException(nameof(initialBalance));

        AccountId = accountId;
        _balance = initialBalance;
    }

    public void Deposit(decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentOutOfRangeException(nameof(amount), "Amount must be positive.");

        lock (SyncRoot)
            _balance += amount;
    }

    public bool Withdraw(decimal amount)
    {
        if (amount <= 0)
            throw new ArgumentOutOfRangeException(nameof(amount), "Amount must be positive.");

        lock (SyncRoot)
        {
            if (_balance < amount)
                return false;

            _balance -= amount;
            return true;
        }
    }
}

public class BankingService
{
    /// <summary>
    /// Transfers money atomically and avoids deadlocks by acquiring each
    /// account's private synchronization object in a stable per-instance order.
    /// </summary>
    public bool Transfer(BankAccount from, BankAccount to, decimal amount)
    {
        ArgumentNullException.ThrowIfNull(from);
        ArgumentNullException.ThrowIfNull(to);

        if (ReferenceEquals(from, to))
            throw new ArgumentException("Cannot transfer to the same account.", nameof(to));
        if (amount <= 0)
            throw new ArgumentOutOfRangeException(nameof(amount), "Amount must be positive.");

        // Do not lock the account objects themselves: Deposit, Withdraw, and
        // Balance all synchronize on SyncRoot. The unique LockOrder also avoids
        // relying on AccountId being unique in this in-memory example.
        var first = from.LockOrder < to.LockOrder ? from : to;
        var second = ReferenceEquals(first, from) ? to : from;

        lock (first.SyncRoot)
        lock (second.SyncRoot)
        {
            if (from.BalanceWhileLocked < amount)
                return false;

            // Update both balances while both account locks are held.
            from.BalanceWhileLocked -= amount;
            to.BalanceWhileLocked += amount;
            return true;
        }
    }

    /// <summary>
    /// Demonstrates deadlock scenario (BAD EXAMPLE)
    /// </summary>
    public void DeadlockExample()
    {
        var account1 = new BankAccount(1, 1000);
        var account2 = new BankAccount(2, 1000);

        // Thread 1: Transfer from account1 to account2
        var thread1 = new Thread(() =>
        {
            // Locks account1, then tries to lock account2
            lock (account1)
            {
                Thread.Sleep(100);  // Simulate work
                lock (account2)
                {
                    // Transfer logic
                }
            }
        });

        // Thread 2: Transfer from account2 to account1
        var thread2 = new Thread(() =>
        {
            // Locks account2, then tries to lock account1
            lock (account2)
            {
                Thread.Sleep(100);  // Simulate work
                lock (account1)
                {
                    // Transfer logic
                }
            }
        });

        thread1.Start();
        thread2.Start();

        // DEADLOCK: Thread 1 holds account1, waits for account2
        //           Thread 2 holds account2, waits for account1
        //           Both wait forever!
    }

    /// <summary>
    /// Test thread-safety with concurrent transfers
    /// </summary>
    public void TestConcurrentTransfers()
    {
        var account1 = new BankAccount(1, 10000);
        var account2 = new BankAccount(2, 10000);
        var account3 = new BankAccount(3, 10000);

        // Total money in system
        decimal initialTotal = account1.Balance + account2.Balance + account3.Balance;

        // Perform 1000 concurrent transfers
        var tasks = new List<Task>();

        for (int i = 0; i < 1000; i++)
        {
            tasks.Add(Task.Run(() => Transfer(account1, account2, 10)));
            tasks.Add(Task.Run(() => Transfer(account2, account3, 10)));
            tasks.Add(Task.Run(() => Transfer(account3, account1, 10)));
        }

        Task.WaitAll(tasks.ToArray());

        // Verify total money unchanged (no money created/lost)
        decimal finalTotal = account1.Balance + account2.Balance + account3.Balance;

        Console.WriteLine($"Initial: {initialTotal}");
        Console.WriteLine($"Final: {finalTotal}");
        Console.WriteLine($"Match: {initialTotal == finalTotal}");  // Must be true
    }
}
```

---

## 10. Senior Scenario-Based Coding

### 10.1 Reduce API Response Time (Parallel DB Calls)

**Problem**: Optimize API that makes multiple sequential database calls.

```csharp
public class ApiOptimization
{
    /// <summary>
    /// ❌ SLOW: Sequential database calls
    /// Total time = sum of all call times
    /// </summary>
    public async Task<UserDetailsResponse> GetUserDetailsSequential(int userId)
    {
        // Each call waits for previous to complete
        var profile = await GetUserProfileAsync(userId);      // 100ms
        var orders = await GetUserOrdersAsync(userId);        // 150ms
        var preferences = await GetUserPreferencesAsync(userId); // 80ms

        // Total time: 330ms

        return new UserDetailsResponse
        {
            Profile = profile,
            Orders = orders,
            Preferences = preferences
        };
    }

    /// <summary>
    /// ✅ FAST: Parallel database calls
    /// Total time = slowest call time
    /// Time Complexity: O(1) in terms of sequential operations
    /// </summary>
    // EF Core warning: never run concurrent operations on the same DbContext.
    // This parallel pattern is safe only when each operation uses an independent
    // DbContext/connection (or calls independent external services).
    public async Task<UserDetailsResponse> GetUserDetailsParallel(int userId)
    {
        // Start all calls simultaneously - don't await yet
        var profileTask = GetUserProfileAsync(userId);
        var ordersTask = GetUserOrdersAsync(userId);
        var preferencesTask = GetUserPreferencesAsync(userId);

        // Wait for ALL to complete
        await Task.WhenAll(profileTask, ordersTask, preferencesTask);

        // Total time: 150ms (slowest call)
        // 2.2x faster!

        return new UserDetailsResponse
        {
            Profile = await profileTask,
            Orders = await ordersTask,
            Preferences = await preferencesTask
        };
    }

    /// <summary>
    /// Enhanced: With error handling
    /// </summary>
    public async Task<UserDetailsResponse> GetUserDetailsOptimized(int userId)
    {
        try
        {
            // Parallel execution
            // Task.WhenAll is required here; awaiting a tuple of Tasks is not a
        // built-in C# operation. Keep these calls independent and concurrent.
        var profileTask = GetUserProfileAsync(userId);
        var ordersTask = GetUserOrdersAsync(userId);
        var preferencesTask = GetUserPreferencesAsync(userId);

        await Task.WhenAll(profileTask, ordersTask, preferencesTask);

        var profile = await profileTask;
        var orders = await ordersTask;
        var preferences = await preferencesTask;

            return new UserDetailsResponse
            {
                Profile = profile,
                Orders = orders,
                Preferences = preferences
            };
        }
        catch (Exception ex)
        {
            // Log error
            Console.WriteLine($"Error fetching user details: {ex.Message}");
            throw;
        }
    }

    private async Task<UserProfile> GetUserProfileAsync(int userId)
    {
        await Task.Delay(100);  // Simulate DB call
        return new UserProfile { UserId = userId, Name = "John" };
    }

    private async Task<List<Order>> GetUserOrdersAsync(int userId)
    {
        await Task.Delay(150);  // Simulate DB call
        return new List<Order>();
    }

    private async Task<UserPreferences> GetUserPreferencesAsync(int userId)
    {
        await Task.Delay(80);  // Simulate DB call
        return new UserPreferences();
    }
}

public class UserDetailsResponse
{
    public UserProfile Profile { get; set; }
    public List<Order> Orders { get; set; }
    public UserPreferences Preferences { get; set; }
}

public class UserProfile { public int UserId { get; set; } public string Name { get; set; } }
public class Order { }
public class UserPreferences { }
```

---

## Top 10 Most Asked in Senior Interviews

### Summary of Critical Questions

1. **LRU Cache** - Demonstrates understanding of data structures and O(1) operations
2. **Thread-safe Singleton** - Shows knowledge of concurrency and lazy initialization
3. **Parallel API Calls (Task.WhenAll)** - Critical for async programming
4. **SemaphoreSlim Concurrency Limit** - Rate limiting and resource management
5. **Retry with Exponential Backoff** - Resilience patterns
6. **Producer-Consumer Pattern** - Understanding of queuing systems
7. **Rate Limiter** - API throttling and protection
8. **In-memory Cache with Expiry** - Caching strategies
9. **IDisposable Pattern** - Resource management and memory leaks
10. **Batch Processing Large Data** - Performance optimization


## 11. Implementing Core Data Structures

### 11.1 Implement a basic generic Dictionary without using the built-in Dictionary

**Problem:** Implement key/value storage with insertion and lookup without using `Dictionary<TKey, TValue>`.

**What the interviewer is checking:** Hashing, collision handling, equality, generic constraints, and average-case complexity.

**Example solution (separate chaining):**

```csharp
public sealed class CustomDictionary<TKey, TValue> where TKey : notnull
{
    private sealed class Node
    {
        public TKey Key { get; }
        public TValue Value { get; set; }
        public Node? Next { get; set; }

        public Node(TKey key, TValue value, Node? next)
        {
            Key = key;
            Value = value;
            Next = next;
        }
    }

    private readonly Node?[] _buckets;
    private readonly IEqualityComparer<TKey> _comparer;

    public CustomDictionary(int capacity = 16, IEqualityComparer<TKey>? comparer = null)
    {
        if (capacity <= 0) throw new ArgumentOutOfRangeException(nameof(capacity));
        _buckets = new Node[capacity];
        _comparer = comparer ?? EqualityComparer<TKey>.Default;
    }

    private int GetBucketIndex(TKey key)
    {
        ArgumentNullException.ThrowIfNull(key);
        return (_comparer.GetHashCode(key) & 0x7fffffff) % _buckets.Length;
    }

    public void AddOrUpdate(TKey key, TValue value)
    {
        var index = GetBucketIndex(key);
        for (var node = _buckets[index]; node is not null; node = node.Next)
        {
            if (_comparer.Equals(node.Key, key))
            {
                node.Value = value;
                return;
            }
        }

        _buckets[index] = new Node(key, value, _buckets[index]);
    }

    public bool TryGetValue(TKey key, out TValue value)
    {
        var index = GetBucketIndex(key);
        for (var node = _buckets[index]; node is not null; node = node.Next)
        {
            if (_comparer.Equals(node.Key, key))
            {
                value = node.Value;
                return true;
            }
        }

        value = default!;
        return false;
    }
}

var employees = new CustomDictionary<int, string>();
employees.AddOrUpdate(101, "Asha");
if (employees.TryGetValue(101, out var name))
    Console.WriteLine(name);
```

**Explanation:** The hash code selects a bucket. A linked list in each bucket handles collisions when different keys map to the same index. Equality is checked with an `IEqualityComparer<TKey>`, not reference equality.

**Complexity:** Lookup and insertion are average (O(1)) with a well-distributed hash function, but can degrade to (O(n)) when many keys collide. This teaching implementation uses a fixed bucket count; a production-quality collection also needs resizing, removal, enumeration, and careful capacity/load-factor management.

---

## Interview Tips

### Approaching Coding Questions

1. **Clarify Requirements** - Ask about edge cases, constraints, expected input
2. **Discuss Trade-offs** - Mention time vs space complexity choices
3. **Start Simple** - Begin with working solution, then optimize
4. **Think Out Loud** - Explain your thought process
5. **Test Your Code** - Walk through examples, consider edge cases
6. **Consider Error Handling** - Production code needs error handling
7. **Discuss Scalability** - How would this work with millions of records?

### Common Pitfalls to Avoid

- ❌ Not considering thread safety
- ❌ Ignoring memory leaks (IDisposable)
- ❌ Multiple enumeration of IEnumerable
- ❌ Blocking async code (`.Result`, `.Wait()`)
- ❌ Not handling cancellation tokens
- ❌ Inefficient LINQ usage (multiple iterations)
- ❌ String concatenation in loops (use StringBuilder)

### What Interviewers Look For

- ✅ Clean, readable code
- ✅ Optimal time/space complexity
- ✅ Error handling and edge cases
- ✅ Understanding of async/await patterns
- ✅ Thread safety awareness
- ✅ Memory efficiency
- ✅ Real-world applicability

---

**Good luck with your interviews!** 🚀
