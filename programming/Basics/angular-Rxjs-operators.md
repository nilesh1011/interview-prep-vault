// 1. Typeahead search: cancels the previous request on a new term
searchProducts(term$: Observable<string>) {
  return term$.pipe(
    switchMap(term => this.http.get<Product[]>(`${this.apiUrl}/products/search?q=${term}`))
  );
}

// 2. Batch fetch: fires all requests in parallel (order not guaranteed)
getProductsParallel(ids: number[]) {
  return from(ids).pipe(
    mergeMap(id => this.http.get<Product>(`${this.apiUrl}/products/${id}`))
  );
}

// 3. Order updates: runs one by one in strict queue order
updateOrdersInOrder(updates$: Observable<OrderUpdate>) {
  return updates$.pipe(
    concatMap(({ orderId, status }) =>
      this.http.put(`${this.apiUrl}/orders/${orderId}`, { status })
    )
  );
}
