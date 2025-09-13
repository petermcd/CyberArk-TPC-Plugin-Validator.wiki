# Parameter Validation

## Description

This check is to ensure that parameter used within the process file are valid CyberArk properties.

## Rational

Using incorrect properties will result in the plugin not functioning as expected.

## Configuration

* Extra: Extra properties that will be considered valid

## Severity

* CRITICAL

## Status

Implemented

## LoggingValueViolation

Check to identify if an invalid value has been assigned to a setting.

### Severity Level

WARNING - On an blank value being assigned
CRITICAL - On an invalid setting being assigned



## ParametersNoParametersSectionViolation

Check to identify if the parameters section exists.

### Severity Level

CRITICAL - On parameters section missing.

## ParametersTokenViolation

Check to identify if an invalid token is present in the parameters section.

### Severity Level

WARNING - On an invalid token type being found

## ParametersDuplicateParametersViolation

Check to identify if a property has been assigned more than once.

### Severity Level

WARNING - On finding a property assigned more than once.

## ParameterMinGreaterThanMaxViolation

Check to identify if SendHumanMin is greater than SendHumanMax

### Severity Level

CRITICAL - On SendHumanMin being greater than SendHumanMax

## ParameterMinLessThanZeroViolation

Check to identify if SendHumanMin is less than 0

### Severity Level

CRITICAL - On SendHumanMin being less than 0

## ParameterMinLessThanZeroViolation

Check to identify if SendHumanMax is less than 0

### Severity Level

CRITICAL - On SendHumanMax being less than 0
