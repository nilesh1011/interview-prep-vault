## Angular Rxjs Operators 


```typescript
// =========================================================================
  // 1. switchMap Pattern (Cancels previous pending requests)
  // Real-world Use Case: Search Auto-complete / Typeahead
  // =========================================================================
  getSearchResults(searchTerm$: Observable<string>): Observable<Product[]> {
    return searchTerm$.pipe(
      switchMap((term: string) => {
        // If a new search term comes in before the prior HTTP request finishes,
        // switchMap automatically cancels the pending HTTP request!
        return this.http.get<Product[]>(`${this.apiUrl}/products/search?q=${term}`);
      })
    );
  }

  // =========================================================================
  // 2. mergeMap Pattern (Runs all requests in parallel / concurrently)
  // Real-world Use Case: Fetching details for multiple selected IDs at once
  // =========================================================================
  getProductDetailsConcurrently(productIds: number[]): Observable<Product> {
    return from(productIds).pipe(
      mergeMap((id: number) => {
        // Fires HTTP requests for all product IDs simultaneously.
        // Responses will emit as soon as each individual request completes (any order).
        return this.http.get<Product>(`${this.apiUrl}/products/${id}`);
      })
    );
  }

  // =========================================================================
  // 3. concatMap Pattern (Executes sequentially in strict queue order)
  // Real-world Use Case: Sequential status updates / Dependent operations
  // =========================================================================
  processOrdersSequentially(orderUpdates$: Observable<OrderUpdate>): Observable<any> {
    return orderUpdates$.pipe(
      concatMap((update: OrderUpdate) => {
        // Ensures Order #1 request is fully finished on the backend 
        // before Order #2 request is sent. Preserves execution order.
        return this.http.put(`${this.apiUrl}/orders/${update.orderId}`, {
          status: update.status
        });
      })
    );
  }
}
