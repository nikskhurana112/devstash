# 📦 DevStash: The Developer's Knowledge Hub

## 🎯 Problem (Core Idea)

Developers keep their essentials scattered across multiple platforms:
- 📝 Code snippets in VS Code or Notion
- 🤖 AI prompts in chats
- 📁 Context files buried in projects
- 🔖 Useful links in bookmarks
- 📄 Docs in random folders
- 💻 Commands in `.txt` files
- 🏗️ Project templates in GitHub gists
- ⌨️ Terminal commands in bash history

**The Result:** Context switching, lost knowledge, and inconsistent workflows.

**The Solution:** DevStash provides **ONE fast, searchable, AI-enhanced hub** for all dev knowledge & resources.

---

## 👥 Users

- **Everyday Developer:** Fast access to snippets, prompts, commands, and links.
- **AI-first Developer:** Saves prompts, contexts, workflows, and system messages.
- **Content Creator / Educator:** Stores code blocks, explanations, and course notes.
- **Full-stack Builder:** Collects patterns, boilerplates, and API examples.

---

## ✨ Features

### A. Items & Item Types
Items are the core entities. Users can access and create items quickly via a drawer interface. URLs follow the pattern `/items/[type]`.

**Default System Types (Cannot be changed):**

| Type | Color | Icon | Content Mode | Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Snippet** | `#3b82f6` (Blue) | 💻 Code | Text | Reusable code blocks |
| **Prompt** | `#8b5cf6` (Purple) | ✨ Sparkles | Text | AI instructions |
| **Command** | `#f97316` (Orange) | ⌨️ Terminal | Text | CLI commands |
| **Note** | `#fde047` (Yellow) | 📝 StickyNote | Text | General documentation |
| **Link** | `#10b981` (Emerald) | 🔗 Link | URL | Useful web resources |
| **File** _(Pro)_ | `#6b7280` (Gray) | 📄 File | File | Context/project files |
| **Image** _(Pro)_| `#ec4899` (Pink) | 🖼️ Image | File | Screenshots, diagrams |

_(Custom types will be supported in future updates)_

### B. Collections
Flexible organization structures that can contain items of any type.
- Items have a **many-to-many** relationship with collections (e.g., a React snippet can be in "React Patterns" and "Interview Prep").
- Examples: _React Patterns_, _Context Files_, _Python Snippets_.

### C. Search
Powerful global search capabilities across:
- Content (Text inside items)
- Tags
- Titles
- Item Types

### D. Authentication
Secure login using **NextAuth.js v5**:
- Email / Password
- GitHub OAuth

### E. Core Functionality
- ⭐️ **Favorites & Pins:** Mark collections/items as favorites, pin items to the top
- 🕒 **Recent:** Access recently used items
- 📥 **Import:** Import code directly from a file
- ✍️ **Markdown Editor:** Rich text editing for text-based items (syntax highlighting included)
- 📤 **Uploads:** File capabilities for file/image types
- 💾 **Export:** Download data in various formats (JSON/ZIP)
- 🌓 **Theme:** Dark mode by default (light mode optional)
- 🏷️ **Multi-Select:** Add/remove items to/from multiple collections simultaneously

### F. AI Features _(Pro Only)_
Powered by `gpt-5-nano`:
- 🤖 Auto-tag suggestions
- 📝 AI Summaries of content
- 🧐 "Explain This Code" capabilities
- 🪄 Prompt Optimizer

---

## 🏗️ Data Architecture

Here is the proposed Prisma schema for the database models.

```prisma
// This is a rough outline of the Prisma Schema

model User {
  id                    String       @id @default(cuid())
  email                 String       @unique
  password              String?      // Optional for OAuth users
  name                  String?
  image                 String?
  
  // Subscription Info
  isPro                 Boolean      @default(false)
  stripeCustomerId      String?      @unique
  stripeSubscriptionId  String?      @unique

  items                 Item[]
  collections           Collection[]
  itemTypes             ItemType[]   // Custom types created by user
  tags                  Tag[]

  createdAt             DateTime     @default(now())
  updatedAt             DateTime     @updatedAt
}

model Item {
  id            String    @id @default(cuid())
  title         String
  contentType   String    // 'text' | 'file'
  content       String?   @db.Text
  fileUrl       String?
  fileName      String?
  fileSize      Int?
  url           String?
  description   String?   @db.Text
  isFavorite    Boolean   @default(false)
  isPinned      Boolean   @default(false)
  language      String?   // For code snippets

  // Relations
  userId        String
  user          User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  itemTypeId    String
  itemType      ItemType  @relation(fields: [itemTypeId], references: [id])

  collections   ItemCollection[]
  tags          Tag[]     // Implicit many-to-many relation

  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
}

model ItemType {
  id        String    @id @default(cuid())
  name      String
  icon      String
  color     String
  isSystem  Boolean   @default(false)

  // Relations
  userId    String?   // Null for system types
  user      User?     @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  items     Item[]

  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt
}

model Collection {
  id            String    @id @default(cuid())
  name          String
  description   String?   @db.Text
  isFavorite    Boolean   @default(false)
  defaultTypeId String?   // Default type for new items

  // Relations
  userId        String
  user          User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  items         ItemCollection[]

  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
}

// Explicit Join Table to track 'addedAt'
model ItemCollection {
  itemId        String
  item          Item        @relation(fields: [itemId], references: [id], onDelete: Cascade)
  collectionId  String
  collection    Collection  @relation(fields: [collectionId], references: [id], onDelete: Cascade)
  
  addedAt       DateTime    @default(now())

  @@id([itemId, collectionId])
}

model Tag {
  id        String    @id @default(cuid())
  name      String
  
  userId    String
  user      User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  items     Item[]    // Implicit many-to-many relation

  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt
  
  @@unique([name, userId])
}
```

### Entity Relationship Diagram
```mermaid
erDiagram
    USER ||--o{ ITEM : creates
    USER ||--o{ COLLECTION : owns
    USER ||--o{ ITEMTYPE : "customizes (optional)"
    USER ||--o{ TAG : manages
    ITEM }o--|| ITEMTYPE : is-of-type
    ITEM }o--o{ TAG : has
    ITEM ||--o{ ITEMCOLLECTION : belongs-to
    COLLECTION ||--o{ ITEMCOLLECTION : contains
    
    USER {
        string id PK
        boolean isPro
        string stripeCustomerId
    }
    ITEM {
        string id PK
        string title
        string contentType
        string content
    }
    ITEMTYPE {
        string id PK
        string name
        boolean isSystem
    }
    COLLECTION {
        string id PK
        string name
    }
    ITEMCOLLECTION {
        datetime addedAt
    }
    TAG {
        string id PK
        string name
    }
```

---

## 🛠️ Tech Stack

- **Framework:** Next.js 16 / React 19 (App Router)
  - SSR pages mapped with dynamic components
  - API Routes for backend (items, uploads, AI)
  - Monorepo structure
- **Language:** TypeScript
- **Database & ORM:** Neon (PostgreSQL cloud) + Prisma 7 (Latest)
  - _Note: Never use `db push`. Use migrations for dev to prod._
- **Caching (TBD):** Redis
- **File Storage:** Cloudflare R2
- **Auth:** Next-Auth v5 (Email/Password & GitHub OAuth)
- **AI Integration:** OpenAI `gpt-5-nano` model
- **Styling:** Tailwind CSS v4 + ShadCN UI

---

## 💰 Monetization (Freemium Model)

_Note: During development, all users will have Pro access._

### Free Tier
- **50** items total
- **3** collections
- All system types (Except files & images)
- Basic search
- No file or image uploads
- No AI features

### Pro Tier ($8/mo or $72/yr)
- **Unlimited** items & collections
- 📄 File & 🖼️ Image uploads
- 🎨 Custom item types (Phase 2)
- 🤖 AI Features (Auto-tagging, Code explain, Prompt optimizer)
- 💾 Export Data (JSON/ZIP)
- ⭐ Priority Support

---

## 🎨 UI/UX Specifications

### General Vibe
- **Style:** Modern, minimal, developer-focused
- **Theme:** Dark mode focus (default) with optional light mode
- **Visuals:** Clean typography, generous whitespace, subtle borders & shadows
- **References:** Notion, Linear, Raycast

### Layout Structure
- **Global:** Sidebar + Main Content (Sidebar collapsible)
- **Sidebar:** Links to Item Types (Snippets, Commands, etc.), Latest Collections
- **Main Area:** Grid of collections
  - Collection cards color-coded based on predominant item type (background color)
  - Items display under collections as nested/dependent cards (border color matching type)
- **Item View:** Quick-access side drawer or modal
- **Mobile:** Desktop-first logic, sidebar becomes a hamburger drawer on mobile

### Micro-Interactions
- Smooth page transitions
- Interactive hover states on cards
- Toast notifications for CRUD actions
- Loading skeletons for asynchronous requests
- Refined Syntax Highlighting for codeblocks
