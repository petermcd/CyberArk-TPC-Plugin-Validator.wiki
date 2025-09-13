# Parameter Validation

## Description

This check is intended to ensure that parameters have appropriate validation.

## Rational

Having validation helps ensure that a parameter exists when expected.

## Configuration

* Enabled: Default(True)

## Severity

* WARNING: If Enabled==True

## Status

Implemented

## CPMParameterNoSectionViolation

Check to identify if the process file contains a "CPM Parameters Validation" section.

### Severity Level

WARNING - On missing a "CPM Parameters Validation" section.

## CPMParameterTokenViolation

Check to identify if the "CPM Parameters Validation" section contains invalid tokens.

### Severity Level

WARNING - On "CPM Parameters Validation" section containing an invalid token.

## CPMParameterUnusedParameterViolation

Check to identify if a CPM parameter that is validated is used in the process file.

### Severity Level

WARNING - On CPM parameter validated but not used.
