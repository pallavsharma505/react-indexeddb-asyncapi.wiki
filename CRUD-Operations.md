# CRUD Operations

Master the essential Create, Read, Update, and Delete operations with React IndexedDB AsyncAPI. This guide covers all the ways to manipulate data in your IndexedDB database.

## Overview

CRUD operations form the foundation of any database interaction. With React IndexedDB AsyncAPI, these operations become simple and intuitive using async/await syntax.

## Create Operations

### Adding Single Records

```typescript
const userStore = dbAPI.query('users');

// Add with auto-generated key
const userId = await userStore.add({
  name: 'John Doe',
  email: 'john@example.com',
  age: 30,
  createdAt: new Date()
});

console.log('User created with ID:', userId);
```

### Adding with Explicit Keys

```typescript
// For stores without auto-increment
const settingsStore = dbAPI.query('settings');

await settingsStore.add({
  key: 'theme',
  value: 'dark'
});

// Or with external key
const logStore = dbAPI.query('logs');
await logStore.add(logData, `log-${Date.now()}`);
```

### Batch Insert Operations

```typescript
const userStore = dbAPI.query('users');

const users = [
  { name: 'Alice', email: 'alice@example.com', age: 25 },
  { name: 'Bob', email: 'bob@example.com', age: 32 },
  { name: 'Charlie', email: 'charlie@example.com', age: 28 }
];

// Efficient batch insert using Promise.all
const userIds = await Promise.all(
  users.map(user => userStore.add(user))
);

console.log('Created users with IDs:', userIds);
```

### Handling Duplicate Keys

```typescript
try {
  await userStore.add({
    email: 'existing@example.com', // Assuming email has unique index
    name: 'Duplicate User'
  });
} catch (error) {
  if (error.name === 'ConstraintError') {
    console.log('User with this email already exists');
    // Handle duplicate gracefully
  } else {
    throw error; // Re-throw unexpected errors
  }
}
```

## Read Operations

### Getting Single Records

```typescript
const userStore = dbAPI.query('users', 'readonly'); // Read-only for better performance

// Get by primary key
const user = await userStore.get(123);
if (user) {
  console.log('Found user:', user);
} else {
  console.log('User not found');
}

// Get by index
const userByEmail = await userStore.index('email').get('john@example.com');
```

### Getting Multiple Records

```typescript
const userStore = dbAPI.query('users', 'readonly');

// Get all records
const allUsers = await userStore.getAll();

// Get limited number of records
const first10Users = await userStore.getAll(undefined, 10);

// Get all keys only (more efficient for checking existence)
const allUserIds = await userStore.getAllKeys();
```

### Querying with Key Ranges

```typescript
const userStore = dbAPI.query('users', 'readonly');

// Users with IDs between 100 and 200
const userRange = await userStore.getAll(
  IDBKeyRange.bound(100, 200)
);

// Users with ID >= 500
const recentUsers = await userStore.getAll(
  IDBKeyRange.lowerBound(500)
);

// Users with ID < 100
const earlyUsers = await userStore.getAll(
  IDBKeyRange.upperBound(100, true) // exclude 100
);
```

### Index-Based Queries

```typescript
const userStore = dbAPI.query('users', 'readonly');

// All users of a specific age
const users25 = await userStore.index('age').getAll(25);

// Users in age range
const youngUsers = await userStore.index('age').getAll(
  IDBKeyRange.bound(18, 30)
);

// Count users by age
const count25 = await userStore.index('age').count(25);

// Check if any users exist with specific criteria
const hasUsers = await userStore.index('age').count() > 0;
```

### Advanced Querying Patterns

```typescript
// Date-based queries
const postStore = dbAPI.query('posts', 'readonly');
const lastWeek = new Date(Date.now() - 7 * 24 * 60 * 60 * 1000);
const recentPosts = await postStore.index('createdAt').getAll(
  IDBKeyRange.lowerBound(lastWeek)
);

// String prefix queries
const userStore = dbAPI.query('users', 'readonly');
const namesStartingWithJ = await userStore.index('name').getAll(
  IDBKeyRange.bound('J', 'J\uffff')
);

// Compound index queries
const orderStore = dbAPI.query('orders', 'readonly');
const userOrders = await orderStore.index('userIdAndStatus').getAll(
  IDBKeyRange.bound([userId, 'pending'], [userId, 'pending'])
);
```

## Update Operations

### Updating with put()

```typescript
const userStore = dbAPI.query('users');

// Get existing user
const user = await userStore.get(123);

if (user) {
  // Update the user
  await userStore.put({
    ...user,
    name: 'Updated Name',
    email: 'updated@example.com',
    updatedAt: new Date()
  });
  console.log('User updated successfully');
}
```

### Partial Updates Pattern

```typescript
const updateUser = async (userId: number, updates: Partial<User>) => {
  const userStore = dbAPI.query('users');
  
  const existingUser = await userStore.get(userId);
  if (!existingUser) {
    throw new Error(`User with ID ${userId} not found`);
  }

  const updatedUser = {
    ...existingUser,
    ...updates,
    updatedAt: new Date()
  };

  await userStore.put(updatedUser);
  return updatedUser;
};

// Usage
await updateUser(123, { 
  name: 'New Name', 
  age: 31 
});
```

### Conditional Updates

```typescript
const updateIfCondition = async (userId: number, condition: (user: User) => boolean, updates: Partial<User>) => {
  const userStore = dbAPI.query('users');
  
  const user = await userStore.get(userId);
  if (!user) return false;

  if (condition(user)) {
    await userStore.put({ ...user, ...updates });
    return true;
  }
  
  return false;
};

// Update only if user is active
const updated = await updateIfCondition(
  123,
  user => user.isActive,
  { lastLoginAt: new Date() }
);
```

### Batch Updates

```typescript
const batchUpdate = async (updates: Array<{ id: number; data: Partial<User> }>) => {
  const userStore = dbAPI.query('users');
  
  // Get all users to update
  const users = await Promise.all(
    updates.map(update => userStore.get(update.id))
  );

  // Perform updates
  const updatePromises = users
    .filter(user => user !== undefined)
    .map((user, index) => 
      userStore.put({
        ...user,
        ...updates[index].data,
        updatedAt: new Date()
      })
    );

  await Promise.all(updatePromises);
};

// Usage
await batchUpdate([
  { id: 1, data: { status: 'active' } },
  { id: 2, data: { status: 'inactive' } },
  { id: 3, data: { lastLoginAt: new Date() } }
]);
```

## Delete Operations

### Deleting Single Records

```typescript
const userStore = dbAPI.query('users');

// Delete by primary key
await userStore.delete(123);
console.log('User deleted');

// Check if user exists before deleting
const user = await userStore.get(123);
if (user) {
  await userStore.delete(123);
  console.log('User deleted successfully');
} else {
  console.log('User not found');
}
```

### Batch Delete Operations

```typescript
const userStore = dbAPI.query('users');

// Delete multiple users by ID
const userIdsToDelete = [1, 2, 3, 4, 5];
await Promise.all(
  userIdsToDelete.map(id => userStore.delete(id))
);

// Delete with key range
const deleteRange = async (minId: number, maxId: number) => {
  const userStore = dbAPI.query('users');
  const cursor = await userStore.openKeyCursor(
    IDBKeyRange.bound(minId, maxId)
  );

  for await (const record of cursor) {
    await userStore.delete(record.key);
  }
};

await deleteRange(100, 200);
```

### Conditional Delete

```typescript
const deleteInactiveUsers = async () => {
  const userStore = dbAPI.query('users');
  const cursor = await userStore.openCursor();

  const toDelete = [];
  for await (const record of cursor) {
    if (!record.value.isActive) {
      toDelete.push(record.key);
    }
  }

  // Delete collected inactive users
  await Promise.all(
    toDelete.map(id => userStore.delete(id))
  );

  return toDelete.length;
};

const deletedCount = await deleteInactiveUsers();
console.log(`Deleted ${deletedCount} inactive users`);
```

### Clear Entire Store

```typescript
const userStore = dbAPI.query('users');

// Delete all records in the store
await userStore.clear();
console.log('All users deleted');
```

## Advanced CRUD Patterns

### Upsert (Insert or Update)

```typescript
const upsertUser = async (userData: User) => {
  const userStore = dbAPI.query('users');
  
  if (userData.id) {
    // Try to update existing user
    const existingUser = await userStore.get(userData.id);
    if (existingUser) {
      await userStore.put(userData);
      return userData.id;
    }
  }

  // Insert new user
  return await userStore.add(userData);
};

// Works for both new and existing users
const userId = await upsertUser({
  id: 123, // May or may not exist
  name: 'John Doe',
  email: 'john@example.com'
});
```

### Atomic Operations

```typescript
const transferData = async (fromId: number, toId: number, amount: number) => {
  const accountStore = dbAPI.query('accounts');
  
  // Get both accounts
  const [fromAccount, toAccount] = await Promise.all([
    accountStore.get(fromId),
    accountStore.get(toId)
  ]);

  if (!fromAccount || !toAccount) {
    throw new Error('One or both accounts not found');
  }

  if (fromAccount.balance < amount) {
    throw new Error('Insufficient funds');
  }

  // Update both accounts atomically (same transaction)
  await Promise.all([
    accountStore.put({
      ...fromAccount,
      balance: fromAccount.balance - amount
    }),
    accountStore.put({
      ...toAccount,
      balance: toAccount.balance + amount
    })
  ]);
};
```

### Optimistic Updates with Rollback

```typescript
const optimisticUpdate = async (userId: number, updates: Partial<User>) => {
  const userStore = dbAPI.query('users');
  
  // Store original data for rollback
  const originalUser = await userStore.get(userId);
  if (!originalUser) {
    throw new Error('User not found');
  }

  try {
    // Apply optimistic update
    const updatedUser = { ...originalUser, ...updates };
    await userStore.put(updatedUser);

    // Simulate external validation
    const isValid = await validateUserData(updatedUser);
    
    if (!isValid) {
      // Rollback on validation failure
      await userStore.put(originalUser);
      throw new Error('Validation failed, changes rolled back');
    }

    return updatedUser;
  } catch (error) {
    // Ensure rollback on any error
    await userStore.put(originalUser);
    throw error;
  }
};
```

## Error Handling in CRUD Operations

### Robust Error Handling

```typescript
const safeCrudOperation = async <T>(
  operation: () => Promise<T>,
  operationName: string
): Promise<T | null> => {
  try {
    return await operation();
  } catch (error) {
    console.error(`${operationName} failed:`, error);

    // Handle specific error types
    switch (error.name) {
      case 'ConstraintError':
        console.log('Constraint violation (duplicate key, etc.)');
        break;
      case 'NotFoundError':
        console.log('Record not found');
        break;
      case 'QuotaExceededError':
        console.log('Storage quota exceeded');
        break;
      case 'TransactionInactiveError':
        console.log('Transaction already completed');
        break;
      default:
        console.log('Unknown error occurred');
    }

    return null;
  }
};

// Usage
const user = await safeCrudOperation(
  () => userStore.get(123),
  'Get User'
);

if (user) {
  console.log('User found:', user);
} else {
  console.log('Operation failed or user not found');
}
```

### Validation Before Operations

```typescript
interface UserValidator {
  validate(user: Partial<User>): string[];
}

const userValidator: UserValidator = {
  validate(user) {
    const errors = [];
    
    if (!user.name || user.name.trim().length < 2) {
      errors.push('Name must be at least 2 characters');
    }
    
    if (!user.email || !/\S+@\S+\.\S+/.test(user.email)) {
      errors.push('Valid email is required');
    }
    
    if (user.age !== undefined && (user.age < 0 || user.age > 150)) {
      errors.push('Age must be between 0 and 150');
    }
    
    return errors;
  }
};

const createUserSafely = async (userData: Omit<User, 'id'>) => {
  // Validate before database operation
  const errors = userValidator.validate(userData);
  if (errors.length > 0) {
    throw new Error(`Validation failed: ${errors.join(', ')}`);
  }

  const userStore = dbAPI.query('users');
  return await userStore.add(userData);
};
```

## Performance Optimization

### Efficient Batch Operations

```typescript
// Efficient batch processing with chunking
const processBatch = async <T>(
  items: T[],
  processor: (item: T) => Promise<void>,
  chunkSize = 100
) => {
  for (let i = 0; i < items.length; i += chunkSize) {
    const chunk = items.slice(i, i + chunkSize);
    await Promise.all(chunk.map(processor));
    
    // Small delay to prevent UI blocking
    await new Promise(resolve => setTimeout(resolve, 0));
  }
};

// Usage for large datasets
await processBatch(
  largeUserArray,
  async (user) => {
    const userStore = dbAPI.query('users');
    await userStore.add(user);
  },
  50 // Process 50 users at a time
);
```

### Memory-Efficient Operations

```typescript
// Use cursors for large datasets instead of getAll()
const processAllUsers = async (processor: (user: User) => Promise<void>) => {
  const userStore = dbAPI.query('users', 'readonly');
  const cursor = await userStore.openCursor();

  for await (const record of cursor) {
    await processor(record.value);
  }
};

// Memory-efficient counting
const countActiveUsers = async (): Promise<number> => {
  const userStore = dbAPI.query('users', 'readonly');
  const cursor = await userStore.openCursor();
  
  let count = 0;
  for await (const record of cursor) {
    if (record.value.isActive) {
      count++;
    }
  }
  
  return count;
};
```

## Next Steps

Now that you've mastered CRUD operations:

- Learn [Querying Data](Querying-Data) for advanced query techniques
- Explore [Cursor Operations](Cursor-Operations) for efficient data iteration
- Study [Transaction Management](Transaction-Management) for complex operations
- Check out [Complete Examples](Complete-Examples) for real-world patterns

---

*These CRUD patterns form the foundation of most database applications. Master them to build robust data-driven applications.*
