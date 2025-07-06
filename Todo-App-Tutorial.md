# Todo App Tutorial

This comprehensive tutorial will guide you through building a complete Todo application using React IndexedDB AsyncAPI. You'll learn all the core concepts while building a practical, real-world application.

## Table of Contents
- [What We'll Build](#what-well-build)
- [Prerequisites](#prerequisites)
- [Project Setup](#project-setup)
- [Database Schema Design](#database-schema-design)
- [Setting Up the Database](#setting-up-the-database)
- [Building the Data Layer](#building-the-data-layer)
- [Creating the UI Components](#creating-the-ui-components)
- [Adding Advanced Features](#adding-advanced-features)
- [Testing and Debugging](#testing-and-debugging)
- [Next Steps](#next-steps)

## What We'll Build

Our Todo app will include:
- ✅ Create, read, update, and delete todos
- 🏷️ Categories and tags
- 📅 Due dates and priorities
- 🔍 Search and filtering
- 📊 Statistics and analytics
- 💾 Offline support with data persistence
- 🔄 Data export/import functionality

## Prerequisites

- Basic knowledge of React and TypeScript
- Node.js and npm/yarn installed
- Understanding of async/await patterns

## Project Setup

### 1. Create React App

```bash
npx create-react-app todo-app --template typescript
cd todo-app
```

### 2. Install Dependencies

```bash
npm install react-indexeddb-asyncapi
npm install @types/react @types/react-dom
```

### 3. Project Structure

```
src/
├── components/
│   ├── TodoList.tsx
│   ├── TodoItem.tsx
│   ├── AddTodo.tsx
│   └── FilterBar.tsx
├── hooks/
│   ├── useTodos.ts
│   └── useDatabase.ts
├── types/
│   └── todo.ts
├── services/
│   └── todoService.ts
├── utils/
│   └── dateUtils.ts
└── App.tsx
```

## Database Schema Design

### 1. Define Data Types

Create `src/types/todo.ts`:

```typescript
export interface Todo {
  id?: number;
  title: string;
  description?: string;
  completed: boolean;
  priority: 'low' | 'medium' | 'high';
  category: string;
  tags: string[];
  dueDate?: Date;
  createdAt: Date;
  updatedAt: Date;
}

export interface Category {
  id?: number;
  name: string;
  color: string;
  createdAt: Date;
}

export interface TodoStats {
  id?: number;
  date: Date;
  totalTodos: number;
  completedTodos: number;
  categories: { [category: string]: number };
}
```

### 2. Database Schema

Create `src/config/database.ts`:

```typescript
import { DatabaseSchema } from 'react-indexeddb-asyncapi';

export const DATABASE_NAME = 'TodoApp';
export const DATABASE_VERSION = 1;

export const DATABASE_SCHEMA: DatabaseSchema = {
  stores: [
    {
      name: 'todos',
      keyPath: 'id',
      autoIncrement: true,
      indexes: [
        { name: 'completed', keyPath: 'completed' },
        { name: 'priority', keyPath: 'priority' },
        { name: 'category', keyPath: 'category' },
        { name: 'dueDate', keyPath: 'dueDate' },
        { name: 'createdAt', keyPath: 'createdAt' },
        { name: 'tags', keyPath: 'tags', multiEntry: true }
      ]
    },
    {
      name: 'categories',
      keyPath: 'id',
      autoIncrement: true,
      indexes: [
        { name: 'name', keyPath: 'name', unique: true }
      ]
    },
    {
      name: 'stats',
      keyPath: 'id',
      autoIncrement: true,
      indexes: [
        { name: 'date', keyPath: 'date', unique: true }
      ]
    }
  ]
};
```

## Setting Up the Database

### 1. Database Service

Create `src/services/database.ts`:

```typescript
import { IndexedDBAsyncAPI } from 'react-indexeddb-asyncapi';
import { DATABASE_NAME, DATABASE_VERSION, DATABASE_SCHEMA } from '../config/database';

class DatabaseService {
  private db: IndexedDBAsyncAPI;
  private initialized: boolean = false;

  constructor() {
    this.db = new IndexedDBAsyncAPI();
  }

  async initialize(): Promise<void> {
    if (this.initialized) return;

    try {
      await this.db.openDatabase(DATABASE_NAME, DATABASE_VERSION, DATABASE_SCHEMA);
      this.initialized = true;
      console.log('Database initialized successfully');
    } catch (error) {
      console.error('Failed to initialize database:', error);
      throw error;
    }
  }

  getDatabase(): IndexedDBAsyncAPI {
    if (!this.initialized) {
      throw new Error('Database not initialized. Call initialize() first.');
    }
    return this.db;
  }

  async isInitialized(): Promise<boolean> {
    return this.initialized;
  }
}

export const databaseService = new DatabaseService();
```

### 2. Database Hook

Create `src/hooks/useDatabase.ts`:

```typescript
import { useEffect, useState } from 'react';
import { databaseService } from '../services/database';

export function useDatabase() {
  const [isReady, setIsReady] = useState(false);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    async function initDatabase() {
      try {
        await databaseService.initialize();
        setIsReady(true);
      } catch (err) {
        setError(err as Error);
      }
    }

    initDatabase();
  }, []);

  return {
    isReady,
    error,
    db: isReady ? databaseService.getDatabase() : null
  };
}
```

## Building the Data Layer

### 1. Todo Service

Create `src/services/todoService.ts`:

```typescript
import { IndexedDBAsyncAPI } from 'react-indexeddb-asyncapi';
import { Todo, Category, TodoStats } from '../types/todo';

export class TodoService {
  constructor(private db: IndexedDBAsyncAPI) {}

  // Todo CRUD Operations
  async createTodo(todo: Omit<Todo, 'id' | 'createdAt' | 'updatedAt'>): Promise<number> {
    const now = new Date();
    const newTodo: Omit<Todo, 'id'> = {
      ...todo,
      createdAt: now,
      updatedAt: now
    };
    
    const id = await this.db.addData('todos', newTodo);
    await this.updateStats();
    return id as number;
  }

  async getTodo(id: number): Promise<Todo | undefined> {
    return await this.db.getData('todos', id);
  }

  async getAllTodos(): Promise<Todo[]> {
    return await this.db.getAllData('todos');
  }

  async updateTodo(todo: Todo): Promise<void> {
    const updatedTodo = {
      ...todo,
      updatedAt: new Date()
    };
    await this.db.updateData('todos', updatedTodo);
    await this.updateStats();
  }

  async deleteTodo(id: number): Promise<void> {
    await this.db.deleteData('todos', id);
    await this.updateStats();
  }

  async toggleTodoComplete(id: number): Promise<void> {
    const todo = await this.getTodo(id);
    if (todo) {
      await this.updateTodo({
        ...todo,
        completed: !todo.completed
      });
    }
  }

  // Query Operations
  async getTodosByCategory(category: string): Promise<Todo[]> {
    return await this.db.getDataByIndex('todos', 'category', category);
  }

  async getTodosByPriority(priority: 'low' | 'medium' | 'high'): Promise<Todo[]> {
    return await this.db.getDataByIndex('todos', 'priority', priority);
  }

  async getCompletedTodos(): Promise<Todo[]> {
    return await this.db.getDataByIndex('todos', 'completed', true);
  }

  async getPendingTodos(): Promise<Todo[]> {
    return await this.db.getDataByIndex('todos', 'completed', false);
  }

  async getTodosByTag(tag: string): Promise<Todo[]> {
    return await this.db.getDataByIndex('todos', 'tags', tag);
  }

  async searchTodos(query: string): Promise<Todo[]> {
    const allTodos = await this.getAllTodos();
    return allTodos.filter(todo =>
      todo.title.toLowerCase().includes(query.toLowerCase()) ||
      todo.description?.toLowerCase().includes(query.toLowerCase()) ||
      todo.tags.some(tag => tag.toLowerCase().includes(query.toLowerCase()))
    );
  }

  // Category Operations
  async createCategory(category: Omit<Category, 'id' | 'createdAt'>): Promise<number> {
    const newCategory: Omit<Category, 'id'> = {
      ...category,
      createdAt: new Date()
    };
    return await this.db.addData('categories', newCategory) as number;
  }

  async getAllCategories(): Promise<Category[]> {
    return await this.db.getAllData('categories');
  }

  async deleteCategory(id: number): Promise<void> {
    await this.db.deleteData('categories', id);
  }

  // Statistics
  async updateStats(): Promise<void> {
    const today = new Date();
    today.setHours(0, 0, 0, 0);

    const allTodos = await this.getAllTodos();
    const completedTodos = allTodos.filter(todo => todo.completed);
    
    const categoryStats: { [category: string]: number } = {};
    allTodos.forEach(todo => {
      categoryStats[todo.category] = (categoryStats[todo.category] || 0) + 1;
    });

    const stats: Omit<TodoStats, 'id'> = {
      date: today,
      totalTodos: allTodos.length,
      completedTodos: completedTodos.length,
      categories: categoryStats
    };

    // Try to update existing stats for today, or create new
    try {
      const existingStats = await this.db.getDataByIndex('stats', 'date', today);
      if (existingStats.length > 0) {
        await this.db.updateData('stats', { ...stats, id: existingStats[0].id });
      } else {
        await this.db.addData('stats', stats);
      }
    } catch (error) {
      console.error('Failed to update stats:', error);
    }
  }

  async getStats(date?: Date): Promise<TodoStats | undefined> {
    const targetDate = date || new Date();
    targetDate.setHours(0, 0, 0, 0);
    
    const stats = await this.db.getDataByIndex('stats', 'date', targetDate);
    return stats[0];
  }

  // Export/Import
  async exportTodos(): Promise<string> {
    const exportData = await this.db.exportDatabase();
    return JSON.stringify(exportData, null, 2);
  }

  async importTodos(jsonData: string): Promise<void> {
    try {
      const importData = JSON.parse(jsonData);
      await this.db.importDatabase(importData);
    } catch (error) {
      throw new Error('Invalid import data format');
    }
  }
}
```

### 2. Todo Hook

Create `src/hooks/useTodos.ts`:

```typescript
import { useState, useEffect, useCallback } from 'react';
import { Todo, Category } from '../types/todo';
import { TodoService } from '../services/todoService';
import { useDatabase } from './useDatabase';

export function useTodos() {
  const { db, isReady } = useDatabase();
  const [todos, setTodos] = useState<Todo[]>([]);
  const [categories, setCategories] = useState<Category[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  const todoService = db ? new TodoService(db) : null;

  const loadTodos = useCallback(async () => {
    if (!todoService) return;
    
    try {
      setLoading(true);
      const [todosData, categoriesData] = await Promise.all([
        todoService.getAllTodos(),
        todoService.getAllCategories()
      ]);
      setTodos(todosData);
      setCategories(categoriesData);
      setError(null);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to load todos');
    } finally {
      setLoading(false);
    }
  }, [todoService]);

  useEffect(() => {
    if (isReady && todoService) {
      loadTodos();
    }
  }, [isReady, loadTodos, todoService]);

  const addTodo = async (todo: Omit<Todo, 'id' | 'createdAt' | 'updatedAt'>) => {
    if (!todoService) return;
    
    try {
      await todoService.createTodo(todo);
      await loadTodos();
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to add todo');
    }
  };

  const updateTodo = async (todo: Todo) => {
    if (!todoService) return;
    
    try {
      await todoService.updateTodo(todo);
      await loadTodos();
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to update todo');
    }
  };

  const deleteTodo = async (id: number) => {
    if (!todoService) return;
    
    try {
      await todoService.deleteTodo(id);
      await loadTodos();
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to delete todo');
    }
  };

  const toggleComplete = async (id: number) => {
    if (!todoService) return;
    
    try {
      await todoService.toggleTodoComplete(id);
      await loadTodos();
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to toggle todo');
    }
  };

  const addCategory = async (category: Omit<Category, 'id' | 'createdAt'>) => {
    if (!todoService) return;
    
    try {
      await todoService.createCategory(category);
      await loadTodos();
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to add category');
    }
  };

  const searchTodos = async (query: string): Promise<Todo[]> => {
    if (!todoService) return [];
    
    try {
      return await todoService.searchTodos(query);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Failed to search todos');
      return [];
    }
  };

  const filterTodos = {
    byCategory: (category: string) => todos.filter(todo => todo.category === category),
    byPriority: (priority: string) => todos.filter(todo => todo.priority === priority),
    byCompleted: (completed: boolean) => todos.filter(todo => todo.completed === completed),
    byTag: (tag: string) => todos.filter(todo => todo.tags.includes(tag))
  };

  return {
    todos,
    categories,
    loading,
    error,
    addTodo,
    updateTodo,
    deleteTodo,
    toggleComplete,
    addCategory,
    searchTodos,
    filterTodos,
    refreshTodos: loadTodos,
    todoService
  };
}
```

## Creating the UI Components

### 1. Main App Component

Update `src/App.tsx`:

```tsx
import React, { useState } from 'react';
import { useTodos } from './hooks/useTodos';
import { TodoList } from './components/TodoList';
import { AddTodo } from './components/AddTodo';
import { FilterBar } from './components/FilterBar';
import { StatsPanel } from './components/StatsPanel';
import './App.css';

function App() {
  const {
    todos,
    categories,
    loading,
    error,
    addTodo,
    updateTodo,
    deleteTodo,
    toggleComplete,
    addCategory,
    searchTodos,
    filterTodos
  } = useTodos();

  const [filter, setFilter] = useState<string>('all');
  const [searchQuery, setSearchQuery] = useState<string>('');
  const [searchResults, setSearchResults] = useState<any[]>([]);

  const handleSearch = async (query: string) => {
    setSearchQuery(query);
    if (query.trim()) {
      const results = await searchTodos(query);
      setSearchResults(results);
    } else {
      setSearchResults([]);
    }
  };

  const getFilteredTodos = () => {
    if (searchQuery.trim()) {
      return searchResults;
    }

    switch (filter) {
      case 'completed':
        return filterTodos.byCompleted(true);
      case 'pending':
        return filterTodos.byCompleted(false);
      case 'high-priority':
        return filterTodos.byPriority('high');
      default:
        return todos;
    }
  };

  if (loading) {
    return (
      <div className="app-loading">
        <div className="spinner">Loading...</div>
      </div>
    );
  }

  if (error) {
    return (
      <div className="app-error">
        <h2>Error</h2>
        <p>{error}</p>
      </div>
    );
  }

  return (
    <div className="app">
      <header className="app-header">
        <h1>📝 Todo App</h1>
        <StatsPanel todos={todos} />
      </header>

      <main className="app-main">
        <div className="app-sidebar">
          <AddTodo 
            onAddTodo={addTodo}
            onAddCategory={addCategory}
            categories={categories}
          />
          
          <FilterBar
            filter={filter}
            onFilterChange={setFilter}
            onSearch={handleSearch}
            searchQuery={searchQuery}
            categories={categories}
          />
        </div>

        <div className="app-content">
          <TodoList
            todos={getFilteredTodos()}
            onUpdateTodo={updateTodo}
            onDeleteTodo={deleteTodo}
            onToggleComplete={toggleComplete}
            categories={categories}
          />
        </div>
      </main>
    </div>
  );
}

export default App;
```

### 2. Todo List Component

Create `src/components/TodoList.tsx`:

```tsx
import React from 'react';
import { Todo, Category } from '../types/todo';
import { TodoItem } from './TodoItem';

interface TodoListProps {
  todos: Todo[];
  onUpdateTodo: (todo: Todo) => void;
  onDeleteTodo: (id: number) => void;
  onToggleComplete: (id: number) => void;
  categories: Category[];
}

export function TodoList({ 
  todos, 
  onUpdateTodo, 
  onDeleteTodo, 
  onToggleComplete,
  categories 
}: TodoListProps) {
  if (todos.length === 0) {
    return (
      <div className="todo-list-empty">
        <p>No todos found. Add your first todo to get started!</p>
      </div>
    );
  }

  return (
    <div className="todo-list">
      {todos.map(todo => (
        <TodoItem
          key={todo.id}
          todo={todo}
          onUpdate={onUpdateTodo}
          onDelete={onDeleteTodo}
          onToggleComplete={onToggleComplete}
          categories={categories}
        />
      ))}
    </div>
  );
}
```

### 3. Todo Item Component

Create `src/components/TodoItem.tsx`:

```tsx
import React, { useState } from 'react';
import { Todo, Category } from '../types/todo';

interface TodoItemProps {
  todo: Todo;
  onUpdate: (todo: Todo) => void;
  onDelete: (id: number) => void;
  onToggleComplete: (id: number) => void;
  categories: Category[];
}

export function TodoItem({ 
  todo, 
  onUpdate, 
  onDelete, 
  onToggleComplete,
  categories 
}: TodoItemProps) {
  const [isEditing, setIsEditing] = useState(false);
  const [editForm, setEditForm] = useState({
    title: todo.title,
    description: todo.description || '',
    priority: todo.priority,
    category: todo.category,
    tags: todo.tags.join(', '),
    dueDate: todo.dueDate ? todo.dueDate.toISOString().split('T')[0] : ''
  });

  const handleSave = () => {
    const updatedTodo: Todo = {
      ...todo,
      title: editForm.title,
      description: editForm.description,
      priority: editForm.priority,
      category: editForm.category,
      tags: editForm.tags.split(',').map(tag => tag.trim()).filter(tag => tag),
      dueDate: editForm.dueDate ? new Date(editForm.dueDate) : undefined
    };
    
    onUpdate(updatedTodo);
    setIsEditing(false);
  };

  const handleCancel = () => {
    setEditForm({
      title: todo.title,
      description: todo.description || '',
      priority: todo.priority,
      category: todo.category,
      tags: todo.tags.join(', '),
      dueDate: todo.dueDate ? todo.dueDate.toISOString().split('T')[0] : ''
    });
    setIsEditing(false);
  };

  const getPriorityColor = (priority: string) => {
    switch (priority) {
      case 'high': return '#ff4757';
      case 'medium': return '#ffa502';
      case 'low': return '#2ed573';
      default: return '#57606f';
    }
  };

  const getCategoryColor = (categoryName: string) => {
    const category = categories.find(cat => cat.name === categoryName);
    return category?.color || '#57606f';
  };

  if (isEditing) {
    return (
      <div className="todo-item editing">
        <div className="todo-edit-form">
          <input
            type="text"
            value={editForm.title}
            onChange={(e) => setEditForm({...editForm, title: e.target.value})}
            placeholder="Todo title"
            className="todo-edit-title"
          />
          
          <textarea
            value={editForm.description}
            onChange={(e) => setEditForm({...editForm, description: e.target.value})}
            placeholder="Description (optional)"
            className="todo-edit-description"
          />
          
          <div className="todo-edit-row">
            <select
              value={editForm.priority}
              onChange={(e) => setEditForm({...editForm, priority: e.target.value as any})}
              className="todo-edit-priority"
            >
              <option value="low">Low</option>
              <option value="medium">Medium</option>
              <option value="high">High</option>
            </select>
            
            <select
              value={editForm.category}
              onChange={(e) => setEditForm({...editForm, category: e.target.value})}
              className="todo-edit-category"
            >
              {categories.map(category => (
                <option key={category.id} value={category.name}>
                  {category.name}
                </option>
              ))}
            </select>
          </div>
          
          <input
            type="text"
            value={editForm.tags}
            onChange={(e) => setEditForm({...editForm, tags: e.target.value})}
            placeholder="Tags (comma-separated)"
            className="todo-edit-tags"
          />
          
          <input
            type="date"
            value={editForm.dueDate}
            onChange={(e) => setEditForm({...editForm, dueDate: e.target.value})}
            className="todo-edit-due-date"
          />
          
          <div className="todo-edit-actions">
            <button onClick={handleSave} className="btn btn-primary">Save</button>
            <button onClick={handleCancel} className="btn btn-secondary">Cancel</button>
          </div>
        </div>
      </div>
    );
  }

  return (
    <div className={`todo-item ${todo.completed ? 'completed' : ''}`}>
      <div className="todo-content">
        <div className="todo-header">
          <input
            type="checkbox"
            checked={todo.completed}
            onChange={() => onToggleComplete(todo.id!)}
            className="todo-checkbox"
          />
          
          <h3 className="todo-title">{todo.title}</h3>
          
          <div className="todo-meta">
            <span 
              className="todo-priority"
              style={{ backgroundColor: getPriorityColor(todo.priority) }}
            >
              {todo.priority}
            </span>
            
            <span 
              className="todo-category"
              style={{ backgroundColor: getCategoryColor(todo.category) }}
            >
              {todo.category}
            </span>
          </div>
        </div>
        
        {todo.description && (
          <p className="todo-description">{todo.description}</p>
        )}
        
        {todo.tags.length > 0 && (
          <div className="todo-tags">
            {todo.tags.map(tag => (
              <span key={tag} className="todo-tag">#{tag}</span>
            ))}
          </div>
        )}
        
        {todo.dueDate && (
          <div className="todo-due-date">
            📅 Due: {todo.dueDate.toLocaleDateString()}
          </div>
        )}
        
        <div className="todo-timestamps">
          <small>Created: {todo.createdAt.toLocaleDateString()}</small>
          {todo.updatedAt !== todo.createdAt && (
            <small>Updated: {todo.updatedAt.toLocaleDateString()}</small>
          )}
        </div>
      </div>
      
      <div className="todo-actions">
        <button onClick={() => setIsEditing(true)} className="btn btn-edit">
          ✏️ Edit
        </button>
        <button onClick={() => onDelete(todo.id!)} className="btn btn-delete">
          🗑️ Delete
        </button>
      </div>
    </div>
  );
}
```

### 4. Add Todo Component

Create `src/components/AddTodo.tsx`:

```tsx
import React, { useState } from 'react';
import { Todo, Category } from '../types/todo';

interface AddTodoProps {
  onAddTodo: (todo: Omit<Todo, 'id' | 'createdAt' | 'updatedAt'>) => void;
  onAddCategory: (category: Omit<Category, 'id' | 'createdAt'>) => void;
  categories: Category[];
}

export function AddTodo({ onAddTodo, onAddCategory, categories }: AddTodoProps) {
  const [form, setForm] = useState({
    title: '',
    description: '',
    priority: 'medium' as const,
    category: categories[0]?.name || '',
    tags: '',
    dueDate: ''
  });

  const [newCategory, setNewCategory] = useState({
    name: '',
    color: '#3742fa'
  });

  const [showCategoryForm, setShowCategoryForm] = useState(false);

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    
    if (!form.title.trim()) return;

    const todo: Omit<Todo, 'id' | 'createdAt' | 'updatedAt'> = {
      title: form.title,
      description: form.description || undefined,
      completed: false,
      priority: form.priority,
      category: form.category,
      tags: form.tags.split(',').map(tag => tag.trim()).filter(tag => tag),
      dueDate: form.dueDate ? new Date(form.dueDate) : undefined
    };

    onAddTodo(todo);
    
    // Reset form
    setForm({
      title: '',
      description: '',
      priority: 'medium',
      category: categories[0]?.name || '',
      tags: '',
      dueDate: ''
    });
  };

  const handleAddCategory = (e: React.FormEvent) => {
    e.preventDefault();
    
    if (!newCategory.name.trim()) return;

    onAddCategory(newCategory);
    
    // Reset category form
    setNewCategory({
      name: '',
      color: '#3742fa'
    });
    setShowCategoryForm(false);
  };

  return (
    <div className="add-todo">
      <h2>Add New Todo</h2>
      
      <form onSubmit={handleSubmit} className="add-todo-form">
        <input
          type="text"
          value={form.title}
          onChange={(e) => setForm({...form, title: e.target.value})}
          placeholder="What needs to be done?"
          required
          className="form-input"
        />
        
        <textarea
          value={form.description}
          onChange={(e) => setForm({...form, description: e.target.value})}
          placeholder="Description (optional)"
          className="form-textarea"
        />
        
        <div className="form-row">
          <select
            value={form.priority}
            onChange={(e) => setForm({...form, priority: e.target.value as any})}
            className="form-select"
          >
            <option value="low">Low Priority</option>
            <option value="medium">Medium Priority</option>
            <option value="high">High Priority</option>
          </select>
          
          <select
            value={form.category}
            onChange={(e) => setForm({...form, category: e.target.value})}
            className="form-select"
          >
            {categories.map(category => (
              <option key={category.id} value={category.name}>
                {category.name}
              </option>
            ))}
          </select>
        </div>
        
        <input
          type="text"
          value={form.tags}
          onChange={(e) => setForm({...form, tags: e.target.value})}
          placeholder="Tags (comma-separated)"
          className="form-input"
        />
        
        <input
          type="date"
          value={form.dueDate}
          onChange={(e) => setForm({...form, dueDate: e.target.value})}
          className="form-input"
        />
        
        <button type="submit" className="btn btn-primary">
          ➕ Add Todo
        </button>
      </form>

      <div className="category-section">
        <button 
          onClick={() => setShowCategoryForm(!showCategoryForm)}
          className="btn btn-secondary"
        >
          {showCategoryForm ? 'Cancel' : '🏷️ Add Category'}
        </button>

        {showCategoryForm && (
          <form onSubmit={handleAddCategory} className="add-category-form">
            <input
              type="text"
              value={newCategory.name}
              onChange={(e) => setNewCategory({...newCategory, name: e.target.value})}
              placeholder="Category name"
              required
              className="form-input"
            />
            
            <input
              type="color"
              value={newCategory.color}
              onChange={(e) => setNewCategory({...newCategory, color: e.target.value})}
              className="form-color"
            />
            
            <button type="submit" className="btn btn-primary">
              Add Category
            </button>
          </form>
        )}
      </div>
    </div>
  );
}
```

## Adding Advanced Features

### 1. Filter Bar Component

Create `src/components/FilterBar.tsx`:

```tsx
import React from 'react';
import { Category } from '../types/todo';

interface FilterBarProps {
  filter: string;
  onFilterChange: (filter: string) => void;
  onSearch: (query: string) => void;
  searchQuery: string;
  categories: Category[];
}

export function FilterBar({ 
  filter, 
  onFilterChange, 
  onSearch, 
  searchQuery,
  categories 
}: FilterBarProps) {
  return (
    <div className="filter-bar">
      <div className="search-section">
        <h3>🔍 Search</h3>
        <input
          type="text"
          value={searchQuery}
          onChange={(e) => onSearch(e.target.value)}
          placeholder="Search todos..."
          className="search-input"
        />
      </div>

      <div className="filter-section">
        <h3>📋 Filters</h3>
        
        <div className="filter-group">
          <h4>Status</h4>
          <label className="filter-option">
            <input
              type="radio"
              name="filter"
              value="all"
              checked={filter === 'all'}
              onChange={(e) => onFilterChange(e.target.value)}
            />
            All Todos
          </label>
          
          <label className="filter-option">
            <input
              type="radio"
              name="filter"
              value="pending"
              checked={filter === 'pending'}
              onChange={(e) => onFilterChange(e.target.value)}
            />
            Pending
          </label>
          
          <label className="filter-option">
            <input
              type="radio"
              name="filter"
              value="completed"
              checked={filter === 'completed'}
              onChange={(e) => onFilterChange(e.target.value)}
            />
            Completed
          </label>
        </div>

        <div className="filter-group">
          <h4>Priority</h4>
          <label className="filter-option">
            <input
              type="radio"
              name="filter"
              value="high-priority"
              checked={filter === 'high-priority'}
              onChange={(e) => onFilterChange(e.target.value)}
            />
            High Priority
          </label>
        </div>

        <div className="filter-group">
          <h4>Categories</h4>
          {categories.map(category => (
            <label key={category.id} className="filter-option">
              <input
                type="radio"
                name="filter"
                value={`category-${category.name}`}
                checked={filter === `category-${category.name}`}
                onChange={(e) => onFilterChange(e.target.value)}
              />
              <span 
                className="category-indicator"
                style={{ backgroundColor: category.color }}
              />
              {category.name}
            </label>
          ))}
        </div>
      </div>
    </div>
  );
}
```

### 2. Statistics Panel

Create `src/components/StatsPanel.tsx`:

```tsx
import React from 'react';
import { Todo } from '../types/todo';

interface StatsPanelProps {
  todos: Todo[];
}

export function StatsPanel({ todos }: StatsPanelProps) {
  const stats = {
    total: todos.length,
    completed: todos.filter(todo => todo.completed).length,
    pending: todos.filter(todo => todo.completed === false).length,
    highPriority: todos.filter(todo => todo.priority === 'high').length,
    overdue: todos.filter(todo => 
      todo.dueDate && 
      new Date(todo.dueDate) < new Date() && 
      !todo.completed
    ).length
  };

  const completionRate = stats.total > 0 
    ? Math.round((stats.completed / stats.total) * 100) 
    : 0;

  return (
    <div className="stats-panel">
      <div className="stat-item">
        <span className="stat-number">{stats.total}</span>
        <span className="stat-label">Total</span>
      </div>
      
      <div className="stat-item">
        <span className="stat-number">{stats.completed}</span>
        <span className="stat-label">Completed</span>
      </div>
      
      <div className="stat-item">
        <span className="stat-number">{stats.pending}</span>
        <span className="stat-label">Pending</span>
      </div>
      
      <div className="stat-item">
        <span className="stat-number">{stats.highPriority}</span>
        <span className="stat-label">High Priority</span>
      </div>
      
      <div className="stat-item">
        <span className="stat-number">{stats.overdue}</span>
        <span className="stat-label">Overdue</span>
      </div>
      
      <div className="stat-item completion-rate">
        <span className="stat-number">{completionRate}%</span>
        <span className="stat-label">Complete</span>
      </div>
    </div>
  );
}
```

## Testing and Debugging

### 1. Database Testing

Create `src/utils/testData.ts`:

```typescript
import { TodoService } from '../services/todoService';
import { databaseService } from '../services/database';

export async function seedTestData() {
  await databaseService.initialize();
  const db = databaseService.getDatabase();
  const todoService = new TodoService(db);

  // Add test categories
  await todoService.createCategory({ name: 'Work', color: '#3742fa' });
  await todoService.createCategory({ name: 'Personal', color: '#2ed573' });
  await todoService.createCategory({ name: 'Shopping', color: '#ffa502' });

  // Add test todos
  const testTodos = [
    {
      title: 'Complete project documentation',
      description: 'Write comprehensive docs for the new feature',
      completed: false,
      priority: 'high' as const,
      category: 'Work',
      tags: ['documentation', 'urgent'],
      dueDate: new Date(Date.now() + 86400000 * 3) // 3 days from now
    },
    {
      title: 'Buy groceries',
      description: 'Milk, bread, eggs, and vegetables',
      completed: false,
      priority: 'medium' as const,
      category: 'Personal',
      tags: ['shopping', 'food'],
      dueDate: new Date(Date.now() + 86400000) // Tomorrow
    },
    {
      title: 'Review pull requests',
      description: '',
      completed: true,
      priority: 'medium' as const,
      category: 'Work',
      tags: ['code-review'],
      dueDate: undefined
    }
  ];

  for (const todo of testTodos) {
    await todoService.createTodo(todo);
  }

  console.log('Test data seeded successfully!');
}
```

### 2. Error Boundaries

Create `src/components/ErrorBoundary.tsx`:

```tsx
import React from 'react';

interface ErrorBoundaryState {
  hasError: boolean;
  error?: Error;
}

export class ErrorBoundary extends React.Component<
  React.PropsWithChildren<{}>, 
  ErrorBoundaryState
> {
  constructor(props: React.PropsWithChildren<{}>) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error: Error): ErrorBoundaryState {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    console.error('TodoApp Error:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return (
        <div className="error-boundary">
          <h2>Something went wrong with the Todo App</h2>
          <details>
            <summary>Error details</summary>
            <pre>{this.state.error?.message}</pre>
          </details>
          <button onClick={() => this.setState({ hasError: false })}>
            Try again
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}
```

## Next Steps

Congratulations! You've built a complete Todo application with React IndexedDB AsyncAPI. Here are some ideas for further enhancement:

### Advanced Features to Add
1. **Real-time sync** with a backend service
2. **Offline-first** architecture with sync when online
3. **Collaborative todos** with multiple users
4. **Rich text editing** for descriptions
5. **File attachments** to todos
6. **Recurring todos** with scheduling
7. **Analytics dashboard** with charts and insights
8. **Data export** to various formats (CSV, JSON, PDF)
9. **Keyboard shortcuts** for power users
10. **Mobile app** using React Native

### Performance Optimizations
1. **Virtual scrolling** for large todo lists
2. **Pagination** for better performance
3. **Background sync** for data operations
4. **Service workers** for offline functionality
5. **Caching strategies** for faster loading

### Additional Resources
- [React Integration Guide](React-Integration) - Advanced React patterns
- [Performance Optimization](Performance-Optimization) - Tips for large datasets
- [Export Import Guide](Export-Import) - Advanced backup strategies
- [API Reference](API-Reference) - Complete API documentation

---

*This tutorial demonstrated the core concepts of React IndexedDB AsyncAPI through a practical, real-world application. The patterns shown here can be adapted for any data-intensive client-side application.*

*Last updated: July 6, 2025*
