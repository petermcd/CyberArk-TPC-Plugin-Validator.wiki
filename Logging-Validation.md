# Logging Validation

## Description

This check is intended to ensure that logging is set to disabled.

## Rational

Logging should be disabled in production by default.

## Configuration

* Enabled: Default(True)

## Severity

* WARNING: If Enabled==True 
* INFO: If Enabled==False

## Status

Implemented

# Conditions

## LoggingEnabledViolation

Check to identify if logging is enabled.

### Severity Level

CRITICAL (Default) - On logging option being enabled.
INFO - On logging option being enabled but the check disabled.

## LoggingSettingNameViolation

Check to identify if an invalid setting has been set.

### Severity Level

WARNING - On a setting existing with an invalid name.

## LoggingTokenViolation

Check to ensure only valid token types are found in the "Debug Information" section.

### Severity Level

WARNING - On an unexpected token type being found in "Debug Information".

## LoggingValueCaseViolation

Check to identify if the value assigned to a setting has the wrong casing.

### Severity Level

WARNING - On a setting value not being in lowercase.

## LoggingValueViolation

Check to identify if an invalid value has been assigned to a setting.

### Severity Level

WARNING - On an invalid setting being assigned