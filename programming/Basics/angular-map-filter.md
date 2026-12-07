## Angular .map() and .filter()

```typescript

// 1. FILTER: फक्त उपलब्ध (isAvailable == true) असणाऱ्या वस्तू निवडणे
const availableProducts = products.filter(p => p.isAvailable);
// Result: Laptop आणि Keyboard चे ऑब्जेक्ट्स मिळतील

// 2. MAP: सर्व वस्तूंची नावे अप्परकेस (Capital) मध्ये बदलणे
const productNames = products.map(p => p.name.toUpperCase());
