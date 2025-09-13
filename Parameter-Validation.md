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

## ParametersDuplicateParametersViolation

Check to identify if a property has been assigned more than once.

### Severity Level

WARNING - On finding a property assigned more than once.

## ParametersMaxInvalidValueViolation

Check to identify if SendHumanMax has an invalid value.

### Severity Level

CRITICAL - On SendHumanMax having an invalid value

## ParametersMaxLessThanZeroViolation

Check to identify if SendHumanMax is less than 0

### Severity Level

## ParametersMinGreaterThanMaxViolation

Check to identify if SendHumanMin is greater than SendHumanMax

### Severity Level

CRITICAL - On SendHumanMin being greater than SendHumanMax

## ParametersMinInvalidValueViolation

Check to identify if SendHumanMin has an invalid value.

### Severity Level

CRITICAL - On SendHumanMin having an invalid value

## ParametersMinLessThanZeroViolation

Check to identify if SendHumanMin is less than 0

### Severity Level

CRITICAL - On SendHumanMin being less than 0

## ParametersNoParametersSectionViolation

Check to identify if the parameters section exists.

### Severity Level

CRITICAL - On parameters section missing.

## ParametersTokenViolation

Check to identify if an invalid token is present in the parameters section.

### Severity Level

WARNING - On an invalid token type being found