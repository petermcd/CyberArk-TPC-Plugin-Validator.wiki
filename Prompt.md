# PromptsConditionCaseMismatchViolation

Check to ensure conditions are declared in the same case as they are used.

### Severity Level

WARNING - On a condition name declaration mismatching usage.

# PromptsDefaultContentViolation

Check to ensure only valid tokens are found outwith condition section of the prompt file.

### Severity Level

WARNING - On a token being found outwith a valid section.

# PromptsDuplicateConditionViolation

Check to ensure only 1 condition exists with the same name.

### Severity Level

WARNING - On finding a condition with the same name more than once.

# PromptsInvalidSectionViolation

Check to ensure only valid sections exist in the prompt file.

### Severity Level

WARNING - On an invalid section being found.

# PromptsNoConditionSectionViolation

Check to identify if the condition section exists.

### Severity Level

CRITICAL - On a condition section being missing in the prompt file.

# PromptsConditionTokenViolation

Check to identify if an invalid token is used in the condition section of the prompt file.

### Severity Level

WARNING - On an invalid prompt in the condition section of the prompt file.

# PromptsUnusedConditionViolation

Check to identify if condition in the prompts file is used in the process file.

### Severity Level

WARNING - On a prompt not utilised.
