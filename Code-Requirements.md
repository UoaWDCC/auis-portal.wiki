# Code Quality
Code quality is essential for this project, as the people using it wouldn't have worked on it. Hundreds of people will use this website and the people who will continue working or maintaining it won't be the same people who designed it. We need to maintain a high code quality level to ensure this website is easy to work on.

## Naming Conventions

### General Naming Information

- Please use descriptive names
- Do NOT use the type within the name (eg. nameString is not a good name)
- Comment your code!
- No need to comment on every line, just use comments to explain anything that could be misunderstood, most of your code should describe itself

### PascalCase
- Component
- Interface
- Type
- Enum
- Parameters

### camelCase
- Variable
- Parameter
- Function
- Method

### CONSTANT_CASE
- Global Constant
- Enum

## Testing Conventions

WIP
- Create unit tests for each page as you work on it; make sure all tests pass. 
- Integration tests to be created for workflows 
- No need to test Material UI components (they should be working "out of the box")

## Cyber Security

WIP
- Make sure API keys are hidden
- Make sure that passwords and banking information is transported safely (Firebase and Stripe JS should handle most of it)
- Before pushing any password collection or payment information to main branch, it must be approved by two experienced people to make sure that information is handled securely. 

