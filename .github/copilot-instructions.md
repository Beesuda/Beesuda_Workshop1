# GitHub Copilot Usage Guidelines

## General Rules

1. **Code Review**
   - Always review GitHub Copilot suggestions thoroughly before accepting them
   - Test the generated code to ensure it works as intended
   - Verify that the suggestions follow our project's coding style and conventions

2. **Security & Privacy**
   - Do not accept suggestions containing sensitive information (API keys, passwords, tokens)
   - Avoid using Copilot for security-critical code sections
   - Review generated code for potential security vulnerabilities

3. **Code Quality**
   - Ensure suggested code follows TypeScript best practices
   - Maintain consistent naming conventions with the existing codebase
   - Keep the code clean, readable, and well-documented

4. **Performance**
   - Review Copilot suggestions for potential performance issues
   - Ensure suggested code follows React performance best practices
   - Avoid accepting unnecessarily complex implementations

5. **Documentation**
   - Use Copilot to help generate documentation comments
   - Always verify and adjust generated documentation to match our standards
   - Add proper JSDoc comments for TypeScript functions and components

## Project-Specific Guidelines

1. **React Components**
   - Verify Copilot suggestions follow our component structure
   - Ensure proper use of TypeScript types and interfaces
   - Maintain consistent usage of shadcn/ui components

2. **State Management**
   - Follow TanStack Query patterns for data fetching
   - Ensure proper error handling in async operations
   - Maintain consistent state management practices

3. **Routing**
   - Follow the established routing patterns using React Router
   - Ensure route definitions match our application structure
   - Maintain proper type safety in route parameters

## Best Practices

1. **When to Use Copilot**
   - Use for boilerplate code generation
   - Use for repetitive coding tasks
   - Use for suggesting common patterns and solutions

2. **When Not to Use Copilot**
   - Complex business logic implementation
   - Security-sensitive features
   - Critical performance-oriented code

3. **Code Integration**
   - Always test Copilot suggestions before committing
   - Ensure suggestions integrate well with existing code
   - Maintain consistent error handling patterns
