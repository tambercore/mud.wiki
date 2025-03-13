# Project Commit Guidelines

| Prefix    | Description                                              |
|-----------|----------------------------------------------------------|
| **add:**  | Add new features or files                                |
| **fix:**  | Address bugs or issues                                   |
| **refactor:** | Change code structure without altering functionality  |
| **doc:**  | Update or add documentation                              |
| **test:** | Add or update tests                                      |
| **style:** | Change formatting, punctuation, or whitespace           |
| **chore:** | Make minor changes that don’t fit other categories      |

- Keep messages concise and clear.
- Use the imperative mood (e.g., "add," "fix," "refactor").
- Include a brief description of what the change entails.
- If necessary, add additional context in a separate line below the main message.

# Rust Coding Guidelines
Whenever possible, adopt a functional coding style in your Rust projects. This approach emphasizes the use of pure functions, higher-order functions, and immutable data, which can lead to cleaner, more predictable code.

## General Formatting

- Use `snake_case` for variable and function names.
- Use `CamelCase` for type and trait names.
- Use `ALL_CAPS` for constants and static variables.
- Indent with four spaces (no tabs).

## Commenting Conventions

- Functions, structs, and other significant code blocks should be separated by three lines of space for readability.  
- Use triple forward slashes (`///`) for documenting functions, providing a clear and structured explanation of their purpose.  
- Utilize block comments (`/* ... */`) within function bodies to clarify complex logic, ensuring each line within the comment block is prefixed with an asterisk (`*`).

## Function Structure

- Place the return type on the same line as the function signature.
- Keep function signatures concise; use type aliases if necessary for clarity.

## Code Style Example
Here is a beautiful example of the standards the project should hold, study the following block, and try to code as similarly as possible.

```rust
pub fn parse_contextual_ruleset(path: &str) -> Result<HashMap<Wordclass, Vec<ContextualRulespec>>, io::Error>
{
    let mut result: HashMap<Wordclass, Vec<ContextualRulespec>> = HashMap::new();
    for line in read_to_string(path)?.lines() {
        let parts: Vec<&str> = line.split_whitespace().collect();

        /* 
        * Brill's original contextual rules are in the form `TAG` `TAG` `NAME` followed by rule-specific paramters, which can be
        * additional tags, or string literals. Here, for each line, it is ensured that the first 3 of the sequence exist to ensure
        * they can be safely accessed. 
        */
        let source: &str = parts.first().ok_or_else(|| Error::new(ErrorKind::InvalidData, "Missing source tag"))?;
        let target: &str = parts.get(1).ok_or_else(|| Error::new(ErrorKind::InvalidData, "Missing target tag"))?;
        let rulestring: &str = parts.get(2).ok_or_else(|| Error::new(ErrorKind::InvalidData, "Missing ruleset ID"))?;

        /* Since `source` and `target` should map to POS tags, the rulespec ID should also map. */
        let source_tag: Wordclass = map_pos_tag(source)?;
        let target_tag: Wordclass = map_pos_tag(target)?;
        let ruleset_id: RulespecID = map_rulespec_id(rulestring)?;

        /* Finally, any additional parameters are collected, before the structure is added to the vector. */
        let parameters: Vec<String> = parts.iter().skip(3).map(|s| s.to_string()).collect();
        let new_rulespec = ContextualRulespec {
            source_tag: source_tag.clone(), target_tag, ruleset_id, parameters,
        };

        /* Append the rule specification into the vector mapping of the source tag, meaning this rule applies to the source tag. */
        result.entry(source_tag).or_default().push(new_rulespec);
    }
    Ok(result)
}
```




