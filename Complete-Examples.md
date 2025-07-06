# Complete Examples

Real-world examples demonstrating how to use React IndexedDB AsyncAPI in various scenarios. These examples show best practices and common patterns for building robust applications.

## Todo Application

A complete todo application with categories, due dates, and search functionality.

### Database Schema

```typescript
import IndexedDBAsyncAPI from 'react-indexeddb-asyncapi';

interface Todo {
  id?: number;
  title: string;
  description?: string;
  completed: boolean;
  priority: 'low' | 'medium' | 'high';
  categoryId?: number;
  dueDate?: Date;
  createdAt: Date;
  updatedAt?: Date;
}

interface Category {
  id?: number;
  name: string;
  color: string;
  createdAt: Date;
}

const todoSchema = (db: IDBDatabase) => {
  // Categories store
  if (!db.objectStoreNames.contains('categories')) {
    const categoryStore = db.createObjectStore('categories', { 
      keyPath: 'id', 
      autoIncrement: true 
    });
    categoryStore.createIndex('name', 'name', { unique: true });
  }

  // Todos store
  if (!db.objectStoreNames.contains('todos')) {
    const todoStore = db.createObjectStore('todos', { 
      keyPath: 'id', 
      autoIncrement: true 
    });
    todoStore.createIndex('completed', 'completed');
    todoStore.createIndex('priority', 'priority');
    todoStore.createIndex('categoryId', 'categoryId');
    todoStore.createIndex('dueDate', 'dueDate');
    todoStore.createIndex('createdAt', 'createdAt');
    todoStore.createIndex('title', 'title');
  }
};
```

### Todo Service Class

```typescript
class TodoService {
  private dbAPI: IndexedDBAsyncAPI;

  constructor() {
    this.dbAPI = new IndexedDBAsyncAPI('todo-app', todoSchema, 1);
  }

  async initialize(): Promise<void> {
    await this.dbAPI.open();
    
    // Create default category if none exist
    const categories = await this.getCategories();
    if (categories.length === 0) {
      await this.createCategory({ name: 'General', color: '#3b82f6' });
    }
  }

  // Category Management
  async createCategory(categoryData: Omit<Category, 'id' | 'createdAt'>): Promise<number> {
    const categoryStore = this.dbAPI.query('categories');
    return await categoryStore.add({
      ...categoryData,
      createdAt: new Date()
    });
  }

  async getCategories(): Promise<Category[]> {
    const categoryStore = this.dbAPI.query('categories', 'readonly');
    return await categoryStore.getAll();
  }

  async updateCategory(id: number, updates: Partial<Category>): Promise<void> {
    const categoryStore = this.dbAPI.query('categories');
    const category = await categoryStore.get(id);
    
    if (!category) {
      throw new Error('Category not found');
    }

    await categoryStore.put({
      ...category,
      ...updates
    });
  }

  async deleteCategory(id: number): Promise<void> {
    const categoryStore = this.dbAPI.query('categories');
    
    // Move todos to default category before deleting
    const todos = await this.getTodosByCategory(id);
    const defaultCategory = (await this.getCategories())[0];
    
    for (const todo of todos) {
      if (todo.id) {
        await this.updateTodo(todo.id, { categoryId: defaultCategory.id });
      }
    }
    
    await categoryStore.delete(id);
  }

  // Todo Management
  async createTodo(todoData: Omit<Todo, 'id' | 'createdAt'>): Promise<number> {
    const todoStore = this.dbAPI.query('todos');
    return await todoStore.add({
      ...todoData,
      createdAt: new Date()
    });
  }

  async getTodos(): Promise<Todo[]> {
    const todoStore = this.dbAPI.query('todos', 'readonly');
    return await todoStore.getAll();
  }

  async getTodosByCategory(categoryId: number): Promise<Todo[]> {
    const todoStore = this.dbAPI.query('todos', 'readonly');
    return await todoStore.index('categoryId').getAll(categoryId);
  }

  async getTodosByPriority(priority: Todo['priority']): Promise<Todo[]> {
    const todoStore = this.dbAPI.query('todos', 'readonly');
    return await todoStore.index('priority').getAll(priority);
  }

  async getCompletedTodos(): Promise<Todo[]> {
    const todoStore = this.dbAPI.query('todos', 'readonly');
    return await todoStore.index('completed').getAll(true);
  }

  async getPendingTodos(): Promise<Todo[]> {
    const todoStore = this.dbAPI.query('todos', 'readonly');
    return await todoStore.index('completed').getAll(false);
  }

  async getOverdueTodos(): Promise<Todo[]> {
    const todoStore = this.dbAPI.query('todos', 'readonly');
    const cursor = await todoStore.index('dueDate').openCursor();
    
    const overdue = [];
    const now = new Date();
    
    for await (const record of cursor) {
      const todo = record.value as Todo;
      if (todo.dueDate && todo.dueDate < now && !todo.completed) {
        overdue.push(todo);
      }
    }
    
    return overdue;
  }

  async searchTodos(query: string): Promise<Todo[]> {
    const todoStore = this.dbAPI.query('todos', 'readonly');
    const cursor = await todoStore.openCursor();
    
    const results = [];
    const searchLower = query.toLowerCase();
    
    for await (const record of cursor) {
      const todo = record.value as Todo;
      if (
        todo.title.toLowerCase().includes(searchLower) ||
        (todo.description && todo.description.toLowerCase().includes(searchLower))
      ) {
        results.push(todo);
      }
    }
    
    return results;
  }

  async updateTodo(id: number, updates: Partial<Todo>): Promise<void> {
    const todoStore = this.dbAPI.query('todos');
    const todo = await todoStore.get(id);
    
    if (!todo) {
      throw new Error('Todo not found');
    }

    await todoStore.put({
      ...todo,
      ...updates,
      updatedAt: new Date()
    });
  }

  async toggleTodo(id: number): Promise<void> {
    const todoStore = this.dbAPI.query('todos');
    const todo = await todoStore.get(id);
    
    if (!todo) {
      throw new Error('Todo not found');
    }

    await todoStore.put({
      ...todo,
      completed: !todo.completed,
      updatedAt: new Date()
    });
  }

  async deleteTodo(id: number): Promise<void> {
    const todoStore = this.dbAPI.query('todos');
    await todoStore.delete(id);
  }

  async deleteCompletedTodos(): Promise<number> {
    const todoStore = this.dbAPI.query('todos');
    const completedTodos = await this.getCompletedTodos();
    
    await Promise.all(
      completedTodos.map(todo => todo.id && todoStore.delete(todo.id))
    );
    
    return completedTodos.length;
  }

  // Statistics
  async getStatistics() {
    const [todos, categories] = await Promise.all([
      this.getTodos(),
      this.getCategories()
    ]);

    const completed = todos.filter(t => t.completed).length;
    const pending = todos.length - completed;
    const overdue = (await this.getOverdueTodos()).length;
    
    const byPriority = {
      high: todos.filter(t => t.priority === 'high' && !t.completed).length,
      medium: todos.filter(t => t.priority === 'medium' && !t.completed).length,
      low: todos.filter(t => t.priority === 'low' && !t.completed).length
    };

    const byCategory = categories.map(category => ({
      category: category.name,
      count: todos.filter(t => t.categoryId === category.id && !t.completed).length
    }));

    return {
      total: todos.length,
      completed,
      pending,
      overdue,
      byPriority,
      byCategory
    };
  }

  // Data Management
  async exportData(): Promise<string> {
    return await this.dbAPI.export();
  }

  async importData(data: string): Promise<void> {
    const keyPaths = {
      'todos': 'id',
      'categories': 'id'
    };
    
    await this.dbAPI.import(data, keyPaths);
  }

  async clearAllData(): Promise<void> {
    await this.dbAPI.clear();
    await this.initialize(); // Recreate with defaults
  }
}
```

### React Hook for Todo Service

```typescript
import { useState, useEffect, useCallback } from 'react';

export const useTodoService = () => {
  const [todoService, setTodoService] = useState<TodoService | null>(null);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const initService = async () => {
      try {
        setIsLoading(true);
        const service = new TodoService();
        await service.initialize();
        setTodoService(service);
        setError(null);
      } catch (err) {
        setError(err instanceof Error ? err.message : 'Failed to initialize todo service');
      } finally {
        setIsLoading(false);
      }
    };

    initService();
  }, []);

  const withErrorHandling = useCallback((operation: () => Promise<any>) => {
    return async () => {
      try {
        return await operation();
      } catch (err) {
        setError(err instanceof Error ? err.message : 'Operation failed');
        throw err;
      }
    };
  }, []);

  return {
    todoService,
    isLoading,
    error,
    withErrorHandling
  };
};
```

## User Management System

A comprehensive user management system with profiles, settings, and activity tracking.

### Database Schema

```typescript
interface User {
  id?: number;
  username: string;
  email: string;
  firstName: string;
  lastName: string;
  avatar?: string;
  role: 'admin' | 'user' | 'moderator';
  isActive: boolean;
  lastLoginAt?: Date;
  createdAt: Date;
  updatedAt?: Date;
}

interface UserProfile {
  userId: number;
  bio?: string;
  website?: string;
  location?: string;
  dateOfBirth?: Date;
  preferences: {
    theme: 'light' | 'dark' | 'system';
    language: string;
    timezone: string;
    notifications: {
      email: boolean;
      push: boolean;
      marketing: boolean;
    };
  };
  updatedAt: Date;
}

interface Activity {
  id?: number;
  userId: number;
  type: 'login' | 'logout' | 'profile_update' | 'password_change' | 'custom';
  description: string;
  metadata?: Record<string, any>;
  timestamp: Date;
}

const userSchema = (db: IDBDatabase) => {
  // Users store
  if (!db.objectStoreNames.contains('users')) {
    const userStore = db.createObjectStore('users', { 
      keyPath: 'id', 
      autoIncrement: true 
    });
    userStore.createIndex('username', 'username', { unique: true });
    userStore.createIndex('email', 'email', { unique: true });
    userStore.createIndex('role', 'role');
    userStore.createIndex('isActive', 'isActive');
    userStore.createIndex('lastLoginAt', 'lastLoginAt');
  }

  // User profiles store
  if (!db.objectStoreNames.contains('userProfiles')) {
    const profileStore = db.createObjectStore('userProfiles', { 
      keyPath: 'userId' 
    });
    profileStore.createIndex('location', 'location');
  }

  // Activities store
  if (!db.objectStoreNames.contains('activities')) {
    const activityStore = db.createObjectStore('activities', { 
      keyPath: 'id', 
      autoIncrement: true 
    });
    activityStore.createIndex('userId', 'userId');
    activityStore.createIndex('type', 'type');
    activityStore.createIndex('timestamp', 'timestamp');
    activityStore.createIndex('userType', ['userId', 'type']);
  }
};
```

### User Management Service

```typescript
class UserManagementService {
  private dbAPI: IndexedDBAsyncAPI;

  constructor() {
    this.dbAPI = new IndexedDBAsyncAPI('user-management', userSchema, 1);
  }

  async initialize(): Promise<void> {
    await this.dbAPI.open();
  }

  // User CRUD Operations
  async createUser(userData: Omit<User, 'id' | 'createdAt'>): Promise<number> {
    const userStore = this.dbAPI.query('users');
    
    // Check for existing username/email
    const [existingUsername, existingEmail] = await Promise.all([
      userStore.index('username').get(userData.username),
      userStore.index('email').get(userData.email)
    ]);

    if (existingUsername) {
      throw new Error('Username already exists');
    }
    
    if (existingEmail) {
      throw new Error('Email already exists');
    }

    const userId = await userStore.add({
      ...userData,
      createdAt: new Date()
    });

    // Create default profile
    await this.createUserProfile({
      userId,
      preferences: {
        theme: 'system',
        language: 'en',
        timezone: Intl.DateTimeFormat().resolvedOptions().timeZone,
        notifications: {
          email: true,
          push: true,
          marketing: false
        }
      },
      updatedAt: new Date()
    });

    // Log user creation activity
    await this.logActivity(userId, 'custom', 'User account created');

    return userId;
  }

  async getUserById(id: number): Promise<User | undefined> {
    const userStore = this.dbAPI.query('users', 'readonly');
    return await userStore.get(id);
  }

  async getUserByUsername(username: string): Promise<User | undefined> {
    const userStore = this.dbAPI.query('users', 'readonly');
    return await userStore.index('username').get(username);
  }

  async getUserByEmail(email: string): Promise<User | undefined> {
    const userStore = this.dbAPI.query('users', 'readonly');
    return await userStore.index('email').get(email);
  }

  async getAllUsers(): Promise<User[]> {
    const userStore = this.dbAPI.query('users', 'readonly');
    return await userStore.getAll();
  }

  async getActiveUsers(): Promise<User[]> {
    const userStore = this.dbAPI.query('users', 'readonly');
    return await userStore.index('isActive').getAll(true);
  }

  async getUsersByRole(role: User['role']): Promise<User[]> {
    const userStore = this.dbAPI.query('users', 'readonly');
    return await userStore.index('role').getAll(role);
  }

  async updateUser(id: number, updates: Partial<User>): Promise<void> {
    const userStore = this.dbAPI.query('users');
    const user = await userStore.get(id);
    
    if (!user) {
      throw new Error('User not found');
    }

    // Validate unique constraints if updating username/email
    if (updates.username && updates.username !== user.username) {
      const existing = await userStore.index('username').get(updates.username);
      if (existing) {
        throw new Error('Username already exists');
      }
    }

    if (updates.email && updates.email !== user.email) {
      const existing = await userStore.index('email').get(updates.email);
      if (existing) {
        throw new Error('Email already exists');
      }
    }

    await userStore.put({
      ...user,
      ...updates,
      updatedAt: new Date()
    });

    // Log update activity
    await this.logActivity(id, 'profile_update', 'User profile updated');
  }

  async deactivateUser(id: number): Promise<void> {
    await this.updateUser(id, { isActive: false });
  }

  async activateUser(id: number): Promise<void> {
    await this.updateUser(id, { isActive: true });
  }

  async deleteUser(id: number): Promise<void> {
    const userStore = this.dbAPI.query('users');
    const profileStore = this.dbAPI.query('userProfiles');
    const activityStore = this.dbAPI.query('activities');

    // Delete user profile
    await profileStore.delete(id);

    // Delete user activities
    const activities = await activityStore.index('userId').getAll(id);
    await Promise.all(
      activities.map(activity => activity.id && activityStore.delete(activity.id))
    );

    // Delete user
    await userStore.delete(id);
  }

  // Profile Management
  async createUserProfile(profileData: UserProfile): Promise<void> {
    const profileStore = this.dbAPI.query('userProfiles');
    await profileStore.add(profileData);
  }

  async getUserProfile(userId: number): Promise<UserProfile | undefined> {
    const profileStore = this.dbAPI.query('userProfiles', 'readonly');
    return await profileStore.get(userId);
  }

  async updateUserProfile(userId: number, updates: Partial<UserProfile>): Promise<void> {
    const profileStore = this.dbAPI.query('userProfiles');
    const profile = await profileStore.get(userId);
    
    if (!profile) {
      throw new Error('User profile not found');
    }

    await profileStore.put({
      ...profile,
      ...updates,
      userId, // Ensure userId is preserved
      updatedAt: new Date()
    });
  }

  // Activity Logging
  async logActivity(
    userId: number, 
    type: Activity['type'], 
    description: string, 
    metadata?: Record<string, any>
  ): Promise<void> {
    const activityStore = this.dbAPI.query('activities');
    
    await activityStore.add({
      userId,
      type,
      description,
      metadata,
      timestamp: new Date()
    });
  }

  async getUserActivities(userId: number, limit?: number): Promise<Activity[]> {
    const activityStore = this.dbAPI.query('activities', 'readonly');
    const cursor = await activityStore.index('userId').openCursor(
      IDBKeyRange.only(userId),
      'prev' // Most recent first
    );

    const activities = [];
    let count = 0;

    for await (const record of cursor) {
      if (limit && count >= limit) break;
      activities.push(record.value);
      count++;
    }

    return activities;
  }

  async getRecentActivities(limit = 50): Promise<Activity[]> {
    const activityStore = this.dbAPI.query('activities', 'readonly');
    const cursor = await activityStore.index('timestamp').openCursor(
      undefined,
      'prev'
    );

    const activities = [];
    let count = 0;

    for await (const record of cursor) {
      if (count >= limit) break;
      activities.push(record.value);
      count++;
    }

    return activities;
  }

  // Authentication Simulation
  async authenticateUser(username: string, password: string): Promise<User | null> {
    // In real app, you'd hash and compare passwords
    const user = await this.getUserByUsername(username);
    
    if (!user || !user.isActive) {
      return null;
    }

    // Update last login
    await this.updateUser(user.id!, { lastLoginAt: new Date() });
    
    // Log login activity
    await this.logActivity(user.id!, 'login', 'User logged in');

    return user;
  }

  async logoutUser(userId: number): Promise<void> {
    await this.logActivity(userId, 'logout', 'User logged out');
  }

  // Statistics and Reports
  async getUserStatistics() {
    const [users, activities] = await Promise.all([
      this.getAllUsers(),
      this.getRecentActivities(1000)
    ]);

    const totalUsers = users.length;
    const activeUsers = users.filter(u => u.isActive).length;
    const usersByRole = {
      admin: users.filter(u => u.role === 'admin').length,
      moderator: users.filter(u => u.role === 'moderator').length,
      user: users.filter(u => u.role === 'user').length
    };

    const recentLogins = activities.filter(a => a.type === 'login' && 
      a.timestamp > new Date(Date.now() - 7 * 24 * 60 * 60 * 1000)
    ).length;

    return {
      totalUsers,
      activeUsers,
      inactiveUsers: totalUsers - activeUsers,
      usersByRole,
      recentLogins
    };
  }

  // Data Management
  async exportData(): Promise<string> {
    return await this.dbAPI.export();
  }

  async importData(data: string): Promise<void> {
    const keyPaths = {
      'users': 'id',
      'userProfiles': 'userId',
      'activities': 'id'
    };
    
    await this.dbAPI.import(data, keyPaths);
  }
}
```

## E-commerce Cart System

A shopping cart system with products, cart management, and order history.

### Database Schema

```typescript
interface Product {
  id?: number;
  name: string;
  description: string;
  price: number;
  category: string;
  sku: string;
  stock: number;
  images: string[];
  isActive: boolean;
  createdAt: Date;
}

interface CartItem {
  id?: number;
  productId: number;
  quantity: number;
  price: number; // Price at time of addition
  addedAt: Date;
}

interface Order {
  id?: number;
  items: Array<{
    productId: number;
    productName: string;
    quantity: number;
    price: number;
  }>;
  totalAmount: number;
  status: 'pending' | 'confirmed' | 'shipped' | 'delivered' | 'cancelled';
  shippingAddress: {
    street: string;
    city: string;
    state: string;
    zipCode: string;
    country: string;
  };
  createdAt: Date;
  updatedAt?: Date;
}

const ecommerceSchema = (db: IDBDatabase) => {
  // Products store
  if (!db.objectStoreNames.contains('products')) {
    const productStore = db.createObjectStore('products', { 
      keyPath: 'id', 
      autoIncrement: true 
    });
    productStore.createIndex('sku', 'sku', { unique: true });
    productStore.createIndex('category', 'category');
    productStore.createIndex('isActive', 'isActive');
    productStore.createIndex('price', 'price');
  }

  // Cart items store
  if (!db.objectStoreNames.contains('cartItems')) {
    const cartStore = db.createObjectStore('cartItems', { 
      keyPath: 'id', 
      autoIncrement: true 
    });
    cartStore.createIndex('productId', 'productId', { unique: true });
  }

  // Orders store
  if (!db.objectStoreNames.contains('orders')) {
    const orderStore = db.createObjectStore('orders', { 
      keyPath: 'id', 
      autoIncrement: true 
    });
    orderStore.createIndex('status', 'status');
    orderStore.createIndex('createdAt', 'createdAt');
  }
};
```

### E-commerce Service

```typescript
class EcommerceService {
  private dbAPI: IndexedDBAsyncAPI;

  constructor() {
    this.dbAPI = new IndexedDBAsyncAPI('ecommerce-app', ecommerceSchema, 1);
  }

  async initialize(): Promise<void> {
    await this.dbAPI.open();
  }

  // Product Management
  async addProduct(productData: Omit<Product, 'id' | 'createdAt'>): Promise<number> {
    const productStore = this.dbAPI.query('products');
    
    // Check for duplicate SKU
    const existing = await productStore.index('sku').get(productData.sku);
    if (existing) {
      throw new Error('Product with this SKU already exists');
    }

    return await productStore.add({
      ...productData,
      createdAt: new Date()
    });
  }

  async getProducts(): Promise<Product[]> {
    const productStore = this.dbAPI.query('products', 'readonly');
    return await productStore.getAll();
  }

  async getActiveProducts(): Promise<Product[]> {
    const productStore = this.dbAPI.query('products', 'readonly');
    return await productStore.index('isActive').getAll(true);
  }

  async getProductsByCategory(category: string): Promise<Product[]> {
    const productStore = this.dbAPI.query('products', 'readonly');
    return await productStore.index('category').getAll(category);
  }

  async searchProducts(query: string): Promise<Product[]> {
    const productStore = this.dbAPI.query('products', 'readonly');
    const cursor = await productStore.openCursor();
    
    const results = [];
    const searchLower = query.toLowerCase();
    
    for await (const record of cursor) {
      const product = record.value as Product;
      if (
        product.isActive &&
        (product.name.toLowerCase().includes(searchLower) ||
         product.description.toLowerCase().includes(searchLower) ||
         product.category.toLowerCase().includes(searchLower))
      ) {
        results.push(product);
      }
    }
    
    return results;
  }

  // Cart Management
  async addToCart(productId: number, quantity: number): Promise<void> {
    const [productStore, cartStore] = [
      this.dbAPI.query('products', 'readonly'),
      this.dbAPI.query('cartItems')
    ];

    const product = await productStore.get(productId);
    if (!product) {
      throw new Error('Product not found');
    }

    if (!product.isActive) {
      throw new Error('Product is not available');
    }

    if (quantity > product.stock) {
      throw new Error('Insufficient stock');
    }

    // Check if item already in cart
    const existingItem = await cartStore.index('productId').get(productId);
    
    if (existingItem) {
      const newQuantity = existingItem.quantity + quantity;
      if (newQuantity > product.stock) {
        throw new Error('Total quantity exceeds available stock');
      }

      await cartStore.put({
        ...existingItem,
        quantity: newQuantity
      });
    } else {
      await cartStore.add({
        productId,
        quantity,
        price: product.price,
        addedAt: new Date()
      });
    }
  }

  async removeFromCart(productId: number): Promise<void> {
    const cartStore = this.dbAPI.query('cartItems');
    const item = await cartStore.index('productId').get(productId);
    
    if (item && item.id) {
      await cartStore.delete(item.id);
    }
  }

  async updateCartQuantity(productId: number, quantity: number): Promise<void> {
    if (quantity <= 0) {
      await this.removeFromCart(productId);
      return;
    }

    const [productStore, cartStore] = [
      this.dbAPI.query('products', 'readonly'),
      this.dbAPI.query('cartItems')
    ];

    const [product, cartItem] = await Promise.all([
      productStore.get(productId),
      cartStore.index('productId').get(productId)
    ]);

    if (!product) {
      throw new Error('Product not found');
    }

    if (quantity > product.stock) {
      throw new Error('Quantity exceeds available stock');
    }

    if (cartItem && cartItem.id) {
      await cartStore.put({
        ...cartItem,
        quantity
      });
    }
  }

  async getCartItems(): Promise<Array<CartItem & { product: Product }>> {
    const [cartStore, productStore] = [
      this.dbAPI.query('cartItems', 'readonly'),
      this.dbAPI.query('products', 'readonly')
    ];

    const cartItems = await cartStore.getAll();
    
    const itemsWithProducts = await Promise.all(
      cartItems.map(async (item) => {
        const product = await productStore.get(item.productId);
        return { ...item, product: product! };
      })
    );

    return itemsWithProducts.filter(item => item.product);
  }

  async getCartTotal(): Promise<number> {
    const cartItems = await this.getCartItems();
    return cartItems.reduce((total, item) => total + (item.price * item.quantity), 0);
  }

  async clearCart(): Promise<void> {
    const cartStore = this.dbAPI.query('cartItems');
    await cartStore.clear();
  }

  // Order Management
  async createOrder(shippingAddress: Order['shippingAddress']): Promise<number> {
    const cartItems = await this.getCartItems();
    
    if (cartItems.length === 0) {
      throw new Error('Cart is empty');
    }

    // Verify stock availability
    const productStore = this.dbAPI.query('products');
    for (const item of cartItems) {
      const currentProduct = await productStore.get(item.productId);
      if (!currentProduct || currentProduct.stock < item.quantity) {
        throw new Error(`Insufficient stock for ${item.product.name}`);
      }
    }

    // Create order
    const orderStore = this.dbAPI.query('orders');
    const totalAmount = await this.getCartTotal();
    
    const orderId = await orderStore.add({
      items: cartItems.map(item => ({
        productId: item.productId,
        productName: item.product.name,
        quantity: item.quantity,
        price: item.price
      })),
      totalAmount,
      status: 'pending',
      shippingAddress,
      createdAt: new Date()
    });

    // Update product stock
    for (const item of cartItems) {
      const product = await productStore.get(item.productId);
      await productStore.put({
        ...product,
        stock: product.stock - item.quantity
      });
    }

    // Clear cart
    await this.clearCart();

    return orderId;
  }

  async getOrders(): Promise<Order[]> {
    const orderStore = this.dbAPI.query('orders', 'readonly');
    const cursor = await orderStore.index('createdAt').openCursor(undefined, 'prev');
    
    const orders = [];
    for await (const record of cursor) {
      orders.push(record.value);
    }
    
    return orders;
  }

  async getOrdersByStatus(status: Order['status']): Promise<Order[]> {
    const orderStore = this.dbAPI.query('orders', 'readonly');
    return await orderStore.index('status').getAll(status);
  }

  async updateOrderStatus(orderId: number, status: Order['status']): Promise<void> {
    const orderStore = this.dbAPI.query('orders');
    const order = await orderStore.get(orderId);
    
    if (!order) {
      throw new Error('Order not found');
    }

    await orderStore.put({
      ...order,
      status,
      updatedAt: new Date()
    });
  }

  // Analytics
  async getSalesStatistics() {
    const [orders, products] = await Promise.all([
      this.getOrders(),
      this.getProducts()
    ]);

    const totalOrders = orders.length;
    const totalRevenue = orders
      .filter(order => order.status !== 'cancelled')
      .reduce((sum, order) => sum + order.totalAmount, 0);

    const ordersByStatus = {
      pending: orders.filter(o => o.status === 'pending').length,
      confirmed: orders.filter(o => o.status === 'confirmed').length,
      shipped: orders.filter(o => o.status === 'shipped').length,
      delivered: orders.filter(o => o.status === 'delivered').length,
      cancelled: orders.filter(o => o.status === 'cancelled').length
    };

    const topProducts = this.calculateTopProducts(orders);
    const lowStockProducts = products.filter(p => p.stock < 10);

    return {
      totalOrders,
      totalRevenue,
      ordersByStatus,
      topProducts,
      lowStockProducts: lowStockProducts.length
    };
  }

  private calculateTopProducts(orders: Order[]) {
    const productSales = new Map<number, { name: string; quantity: number; revenue: number }>();

    orders
      .filter(order => order.status !== 'cancelled')
      .forEach(order => {
        order.items.forEach(item => {
          const existing = productSales.get(item.productId) || { 
            name: item.productName, 
            quantity: 0, 
            revenue: 0 
          };
          
          existing.quantity += item.quantity;
          existing.revenue += item.quantity * item.price;
          
          productSales.set(item.productId, existing);
        });
      });

    return Array.from(productSales.values())
      .sort((a, b) => b.revenue - a.revenue)
      .slice(0, 5);
  }
}
```

These examples demonstrate real-world usage patterns including:

- Complex database schemas with relationships
- Service layer architecture
- Error handling and validation
- Batch operations and transactions
- Search and filtering
- Data analytics and reporting
- React integration patterns

Continue with other wiki pages to learn more specific techniques:
- [Cursor Operations](Cursor-Operations) for efficient data iteration
- [Performance Optimization](Performance-Optimization) for scaling
- [Error Handling](Error-Handling) for robust applications
