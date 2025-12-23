# Claude Code Skills

This directory is for custom Claude Code skills specific to this project.

## What are Skills?

Skills are custom commands (slash commands) that extend Claude Code's functionality for project-specific workflows. They're invoked with `/skill-name` in the chat.

## Creating Custom Skills

Skills are TypeScript files that define commands Claude Code can execute. See the [Claude Code documentation](https://docs.anthropic.com/claude-code) for detailed instructions.

## Example Skill Ideas for This Project

### 1. Reindex Skill (`/reindex`)

Automates the process of cleaning and re-indexing course documents:

```typescript
// reindex.ts
export default async function reindex(context) {
  await context.exec('rm -rf backend/chroma_db');
  await context.exec('cd backend && uv run python document_processor.py');
  await context.log('ChromaDB reindexed successfully!');
}
```

**Usage**: `/reindex`
**Purpose**: Clean ChromaDB and re-index all course documents

---

### 2. Health Check Skill (`/health`)

Checks if the API server is running and healthy:

```typescript
// health.ts
export default async function health(context) {
  try {
    const response = await context.fetch('http://localhost:8000/api/courses');
    const data = await response.json();
    await context.log(`✓ Server is healthy. Found ${data.total_courses} courses.`);
  } catch (error) {
    await context.log('✗ Server is not responding. Run ./run.sh to start it.');
  }
}
```

**Usage**: `/health`
**Purpose**: Verify server is running and accessible

---

### 3. Add Course Skill (`/add-course`)

Guides through adding a new course document:

```typescript
// add-course.ts
export default async function addCourse(context, filename: string) {
  if (!filename) {
    await context.log('Usage: /add-course <filename>');
    return;
  }

  await context.log(`1. Place ${filename} in the docs/ directory`);
  await context.log('2. Run /reindex to index the new course');
  await context.log('3. Restart the server to load changes');
}
```

**Usage**: `/add-course course.pdf`
**Purpose**: Instructions for adding new course materials

---

### 4. Test Search Skill (`/test-search`)

Tests vector search directly without running the full server:

```typescript
// test-search.ts
export default async function testSearch(context, query: string) {
  if (!query) {
    await context.log('Usage: /test-search <query>');
    return;
  }

  const code = `
from backend.vector_store import VectorStore
store = VectorStore()
results = store.search("${query}", limit=5)
for i, result in enumerate(results.results, 1):
    print(f"{i}. {result['course_title']} - Lesson {result.get('lesson_number', 'N/A')}")
    print(f"   {result['content'][:100]}...")
`;

  await context.exec(`cd backend && uv run python -c '${code}'`);
}
```

**Usage**: `/test-search how does MCP work`
**Purpose**: Test vector search without starting the server

---

## Installing Skills

1. Create a `.ts` file in this directory
2. Implement the skill function (see examples above)
3. Restart Claude Code to load the new skill
4. Use with `/skill-name` in the chat

## Skill Best Practices

- Keep skills focused on single tasks
- Provide clear usage instructions in error messages
- Use descriptive names that indicate the skill's purpose
- Test skills thoroughly before committing
- Document what each skill does in this README

## Current Skills

*(Add your custom skills here as you create them)*

- None yet - create your first skill above!

## Resources

- [Claude Code Skills Documentation](https://docs.anthropic.com/claude-code/skills)
- [Claude Agent SDK](https://docs.anthropic.com/claude-agent-sdk)
