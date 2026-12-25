# RxJS Flattening Operators Examples

Quick reference for **`switchMap`**, **`mergeMap`**, and **`concatMap`** in Angular/TypeScript.

## 1. `switchMap` — Typeahead Search
Cancels the previous pending request whenever a new value arrives.

```ts
// 1. Typeahead search: cancels the previous request on a new term
searchProducts(term$: Observable<string>) {
  return term$.pipe(
    switchMap(term => this.http.get<Product[]>(`${this.apiUrl}/products/search?q=${term}`))
  );
}
```

## 2. `mergeMap` — Batch Fetch (Parallel)
Fires all requests concurrently; order of responses is not guaranteed.

```ts
// 2. Batch fetch: fires all requests in parallel (order not guaranteed)
getProductsParallel(ids: number[]) {
  return from(ids).pipe(
    mergeMap(id => this.http.get<Product>(`${this.apiUrl}/products/${id}`))
  );
}
```

## 3. `concatMap` — Order Updates (Sequential)
Executes requests one by one in a strict queue order, preserving sequence.

```ts
// 3. Order updates: runs one by one in strict queue order
updateOrdersInOrder(updates$: Observable<OrderUpdate>) {
  return updates$.pipe(
    concatMap(({ orderId, status }) =>
      this.http.put(`${this.apiUrl}/orders/${orderId}`, { status })
    )
  );
}
```

---

### Quick Summary
* **`switchMap`** → Latest wins (cancels old)
* **`mergeMap`** → All at once (parallel, fastest first)
* **`concatMap`** → Queue one by one (strict order preserved)
