# CyberArk TPC Plugin Validator

The aim of this repository is to provide tools for validating custom CyberArk TPC plugins. This will enable users to implement a CICD process ensuring that the structure and makeup of the plugin is as it should be.

# Expected Feature Set

| Name                | Description                                                                                  | Status |
|---------------------|----------------------------------------------------------------------------------------------|--------|
| State Check         | Ensure states are defined                                                                    |        |
| Orphan States       | Ensure states are not orphaned (i.e. unless a state is FAIL or END it has a valid next step) |        |
| Floating State      | Ensure states have a valid entry point                                                       |        |
| Valid INIT State    | Ensure that the init state exists                                                            |        |
| Valid End State     | Ensure that all end states are either END or FAIL                                            |        |
| Property Validation | Ensure properties are valid CyberArk properties                                              |        |
| Variable Validation | Ensure local variables are created and valid at the time of execution                        |        |
| Property Validation | Ensure existing properties have validation (configurable)                                    |        |
| Logging Value       | Ensure logging configuration is missing or disabled (configurable).                          |        |


