# Rule Sets

The following is a list of rules the package checks for.

## Valid State

### Description

This check is intended to ensure that states are defined in the process file.

### Rational

If a state is missing from the process file the plugin will fail to run.

### Status

To be implemented

## Floating State

### Description

A floating state is a state that does not have a valid path to reach it. This check is intended to identify if such a state exists.

### Rational

A floating state cannot be reached, therefore, is extraneous to the plugin and potentially making the process file more complicated than it need be.

### Status

To be implemented

## Orphan States

### Description

This check is intended to identify states that do not have a valid progression to another state.

### Rational

If such a state is reached, it will cause the plugin to fail.

### Status

To be implemented

## Unused FAIL

### Description

This check is to identify if the process file contains any FAIL endpoints that is not used.

### Rational

This could identify that an expected failure has not been catered for in the process file and causes unexpected failures in production.

### Status

To be implemented

## Unused Prompt

### Description

This check is to identify if the prompt file contains any prompt that is not used in the process file.

### Rational

This could identify that an expected condition has not been catered for in the process file and causes unexpected failures in production.

### Status

To be implemented

## Valid INIT State

### Description

This check is to ensure that the plugin has a valid init state.

### Rational

No INIT state means that the plugin has no entry point into the process and will not run.

### Status

To be implemented

## Valid END State

### Description

This check is to ensure that a valid END state exists and can be reached.

### Rational

Failure to reach an END state means the plugin has no success endpoints.

### Status

To be implemented

## Property Validation

### Description

This check is to ensure that properties used within the process file are valid CyberArk properties.

### Rational

Using incorrect properties will result in the plugin not functioning as expected.

### Configuration

* Extra: Extra properties that will be considered valid

### Status

To be implemented

## Variable Validation

### Description

This check is intended to check if variables used in states are valid and have been assigned a value at the point the state could be executed.

### Rational

Failure to populate a variable at the appropriate time will cause a plugin/process failure.

### Status

To be implemented

## Parameter Validation

### Description

This check is intended to ensure that parameters have appropriate validation.

### Rational

Having validation helps ensure that a parameter exists when expected.

### Configuration

* Enabled: Default(True)

### Status

To be implemented

## Logging Validation

### Description

This check is intended to ensure that logging is set to disabled.

### Rational

Logging should be disabled in production by default.

### Configuration

* Enabled: Default(True)

### Status

To be implemented





