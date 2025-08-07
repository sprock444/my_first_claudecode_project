# Claude Code Starter Cheatsheet

## Initial Setup
```bash
# Install Claude Code (one-time setup)
sudo npm install -g @anthropic-ai/claude-code

# Verify installation
claude-code --version

# Get help anytime
claude-code --help
```

## Project Organization
```bash
# Create your main projects folder
mkdir claude-projects
cd claude-projects

# Create a new project
mkdir my-new-app
cd my-new-app

# Start Claude Code in current folder
claude-code
```

## Essential Terminal Navigation
```bash
pwd                    # Show current location
ls                     # List files/folders
cd folder-name         # Go into a folder
cd ..                  # Go up one level
cd ~                   # Go to home directory
cd ~/claude-projects   # Go directly to your projects
```

## Starting Your First Project
1. **Navigate to project folder:** `cd ~/claude-projects/my-app`
2. **Launch Claude Code:** `claude-code`
3. **Start chatting:** Type your request in natural language

## Natural Language Prompts That Work Well
- **"Create a simple HTML page with a header and navigation"**
- **"Build a todo list app with add/delete functionality"**
- **"Make a contact form with email validation"**
- **"Add CSS styling to make this look modern"**
- **"Fix the bug where the button doesn't work on mobile"**
- **"Explain what this code does in simple terms"**

## Viewing Your Work
```bash
# Open HTML file in browser (Mac)
open index.html

# Open current folder in Finder (Mac)
open .

# Open folder in VS Code (if installed)
code .
```

## File Management Tips
- Claude creates files like `index.html`, `style.css`, `script.js`
- Always work inside your project folder
- Save/backup important projects
- You can edit files manually after Claude creates them

## Common Claude Code Commands
```bash
claude-code                    # Start interactive session
claude-code "create a login"   # One-shot command
claude-code --model sonnet     # Use specific model
```

## Best Practices
- **Be specific:** "Create a responsive navbar" vs "make a menu"
- **Ask for explanations:** "Explain how this CSS grid works"
- **Request modifications:** "Make the buttons bigger and blue"
- **Test frequently:** Open files in browser after changes
- **Keep projects organized:** One folder per project

## Troubleshooting
- **Can't find files?** Use `ls` to list current folder contents
- **Lost in terminal?** Use `pwd` to see where you are
- **Need to start over?** `cd ~/claude-projects` to get back to base
- **API key issues?** Claude will prompt you to enter it

## Quick Project Workflow
1. **Create project folder:** `mkdir my-app && cd my-app`
2. **Start Claude:** `claude-code`
3. **Describe what you want:** Natural language prompt
4. **View result:** `open index.html` (or relevant file)
5. **Make changes:** Chat with Claude for modifications
6. **Repeat:** Iterate until satisfied

## Remember
- Claude Code creates real files on your computer
- You need to manually open them to see results (unlike Lovable)
- Everything happens through conversation - no coding required!
- Your files are yours to keep and modify however you want