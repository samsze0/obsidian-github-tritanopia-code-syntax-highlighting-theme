# Theme Demo

This file demonstrates the GitHub tritanopia code syntax highlighting theme with various programming languages and inline code snippets.

## TypeScript

Here's a TypeScript interface and function with inline code like `useState` and `useEffect`:

```typescript
interface User {
  id: number;
  name: string;
  email?: string;
  roles: Role[];
}

async function fetchUserData(userId: number): Promise<User | null> {
  try {
    const response = await fetch(`/api/users/${userId}`);
    if (!response.ok) {
      throw new Error('Failed to fetch user');
    }
    return await response.json();
  } catch (error) {
    console.error('Error fetching user:', error);
    return null;
  }
}
```

## Python

Python code with classes and decorators, plus inline `@property` decorator:

```python
from typing import List, Optional
import asyncio

class DatabaseManager:
    def __init__(self, connection_string: str):
        self.connection_string = connection_string
        self._connection = None

    @property
    def is_connected(self) -> bool:
        return self._connection is not None

    async def execute_query(self, query: str, params: Optional[List] = None) -> List[dict]:
        """Execute a database query and return results."""
        if not self.is_connected:
            await self.connect()

        # Simulate query execution
        results = []
        for i in range(10):
            results.append({"id": i, "value": f"item_{i}"})

        return results

# Usage example
async def main():
    db = DatabaseManager("postgresql://localhost/mydb")
    data = await db.execute_query("SELECT * FROM users WHERE active = %s", [True])
    print(f"Found {len(data)} active users")
```

## Rust

Rust code with structs and match expressions, including inline `Option<T>` type:

```rust
use std::collections::HashMap;
use serde::{Deserialize, Serialize};

#[derive(Debug, Serialize, Deserialize)]
struct Config {
    pub server_port: u16,
    pub database_url: String,
    pub features: Vec<String>,
}

impl Config {
    pub fn new() -> Result<Self, Box<dyn std::error::Error>> {
        let config = Config {
            server_port: 8080,
            database_url: "postgres://localhost/app".to_string(),
            features: vec!["auth".to_string(), "logging".to_string()],
        };
        Ok(config)
    }
}

fn process_request(data: &str) -> Option<String> {
    match data {
        "ping" => Some("pong".to_string()),
        "status" => Some("healthy".to_string()),
        _ => None,
    }
}

// Macro usage
macro_rules! log_info {
    ($($arg:tt)*) => {
        println!("[INFO] {}", format!($($arg)*));
    };
}
```

## CSS

CSS with custom properties and animations, inline `flexbox` and `grid`:

```css
:root {
  --primary-color: #0066cc;
  --secondary-color: #ff6600;
  --text-color: #333333;
  --background-color: #ffffff;
  --border-radius: 8px;
}

.card {
  background: var(--background-color);
  border: 2px solid var(--primary-color);
  border-radius: var(--border-radius);
  padding: 1.5rem;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 12px rgba(0, 0, 0, 0.15);
}

@keyframes slideIn {
  0% {
    opacity: 0;
    transform: translateX(-100%);
  }
  100% {
    opacity: 1;
    transform: translateX(0);
  }
}

.grid-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1rem;
  animation: slideIn 0.6s ease-out;
}
```

## HTML

HTML with semantic elements and inline `aria-label` attributes:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Demo Page</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header class="main-header">
        <nav aria-label="Main navigation">
            <ul class="nav-list">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <section class="hero">
            <h1>Welcome to Our Site</h1>
            <p>This is a demonstration of HTML structure.</p>
            <button type="button" class="cta-button" aria-describedby="cta-description">
                Get Started
            </button>
            <div id="cta-description" class="sr-only">
                Click to begin your journey with us
            </div>
        </section>

        <article class="content">
            <h2>Featured Content</h2>
            <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
        </article>
    </main>

    <footer>
        <p>&copy; 2024 Demo Site. All rights reserved.</p>
    </footer>
</body>
</html>
```

## Go

Go code with goroutines and channels, plus inline `context.Context`:

```go
package main

import (
    "context"
    "fmt"
    "log"
    "sync"
    "time"
)

type Worker struct {
    id   int
    jobs chan Job
    wg   *sync.WaitGroup
}

type Job struct {
    ID   int    `json:"id"`
    Data string `json:"data"`
}

func (w *Worker) Start(ctx context.Context) {
    defer w.wg.Done()

    for {
        select {
        case job := <-w.jobs:
            if err := w.processJob(job); err != nil {
                log.Printf("Worker %d failed to process job %d: %v", w.id, job.ID, err)
            }
        case <-ctx.Done():
            fmt.Printf("Worker %d shutting down\n", w.id)
            return
        }
    }
}

func (w *Worker) processJob(job Job) error {
    // Simulate work
    time.Sleep(100 * time.Millisecond)
    fmt.Printf("Worker %d processed job %d: %s\n", w.id, job.ID, job.Data)
    return nil
}

func main() {
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()

    jobs := make(chan Job, 10)
    var wg sync.WaitGroup

    // Start workers
    for i := 0; i < 3; i++ {
        worker := &Worker{
            id:   i,
            jobs: jobs,
            wg:   &wg,
        }
        wg.Add(1)
        go worker.Start(ctx)
    }

    // Send jobs
    for i := 0; i < 10; i++ {
        jobs <- Job{ID: i, Data: fmt.Sprintf("task-%d", i)}
    }
    close(jobs)

    wg.Wait()
    fmt.Println("All workers finished")
}
```

## TypeScript React (TSX)

React component with hooks and inline `JSX` elements:

```typescriptreact
import React, { useState, useEffect, useCallback } from 'react';
import { User, ApiResponse } from '../types';

interface UserListProps {
  users: User[];
  onUserSelect: (user: User) => void;
  loading?: boolean;
}

const UserList: React.FC<UserListProps> = ({
  users,
  onUserSelect,
  loading = false
}) => {
  const [selectedId, setSelectedId] = useState<number | null>(null);
  const [searchTerm, setSearchTerm] = useState('');

  const filteredUsers = users.filter(user =>
    user.name.toLowerCase().includes(searchTerm.toLowerCase()) ||
    user.email?.toLowerCase().includes(searchTerm.toLowerCase())
  );

  const handleUserClick = useCallback((user: User) => {
    setSelectedId(user.id);
    onUserSelect(user);
  }, [onUserSelect]);

  useEffect(() => {
    // Reset selection when users change
    setSelectedId(null);
  }, [users]);

  if (loading) {
    return (
      <div className="loading-spinner">
        <div className="spinner" aria-label="Loading users..." />
      </div>
    );
  }

  return (
    <div className="user-list">
      <div className="search-container">
        <input
          type="text"
          placeholder="Search users..."
          value={searchTerm}
          onChange={(e) => setSearchTerm(e.target.value)}
          className="search-input"
        />
      </div>

      <ul className="users" role="list">
        {filteredUsers.map(user => (
          <li
            key={user.id}
            className={`user-item ${selectedId === user.id ? 'selected' : ''}`}
            onClick={() => handleUserClick(user)}
            role="listitem"
            tabIndex={0}
            onKeyPress={(e) => {
              if (e.key === 'Enter' || e.key === ' ') {
                handleUserClick(user);
              }
            }}
          >
            <div className="user-info">
              <h3 className="user-name">{user.name}</h3>
              {user.email && (
                <p className="user-email">{user.email}</p>
              )}
              <span className="user-roles">
                {user.roles.map(role => role.name).join(', ')}
              </span>
            </div>
          </li>
        ))}
      </ul>

      {filteredUsers.length === 0 && (
        <div className="empty-state">
          <p>No users found matching "{searchTerm}"</p>
        </div>
      )}
    </div>
  );
};

export default UserList;
```

## JSON

Configuration file example with inline `"key": "value"` pairs:

```json
{
  "name": "my-awesome-app",
  "version": "1.2.3",
  "description": "A demonstration application",
  "main": "src/index.ts",
  "scripts": {
    "dev": "vite dev",
    "build": "tsc && vite build",
    "test": "vitest run",
    "lint": "eslint src --ext .ts,.tsx",
    "format": "prettier --write src/**/*.{ts,tsx}"
  },
  "dependencies": {
    "react": "^18.2.0",
    "typescript": "^5.0.0",
    "vite": "^4.3.0"
  },
  "devDependencies": {
    "@types/react": "^18.2.0",
    "eslint": "^8.42.0",
    "prettier": "^2.8.8",
    "vitest": "^0.32.0"
  },
  "keywords": ["react", "typescript", "vite"],
  "author": "Your Name",
  "license": "MIT"
}
```

## Inline Code Examples

Throughout this demo, we've used various inline code snippets like `useState`, `useEffect`, `Option<T>`, `flexbox`, `grid`, `aria-label`, `context.Context`, and `JSX` to show how the theme handles both block and inline code formatting.

You can also reference specific functions like `fetchUserData()`, variables like `selectedId`, or file paths like `src/components/UserList.tsx` within regular text.
