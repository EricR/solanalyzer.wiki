The following is a list of issues that solanalyzer is capable of checking for.


| Analyzer                  | Issue                      | Severity | Description                                                                                                                                                      |
|---------------------------|----------------------------|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Solidity Compiler Version | Compiler Bug               | Varies   | See https://solidity.readthedocs.io/en/v0.4.24/bugs.html for a full list.                                                                                        |
| Solidity Compiler Version | Missing Pragma Declaration | Info     | No pragma was declared.                                                                                                                                          |
| Solidity Compiler Version | Outdated Solidity Compiler | Info     | A given pragma version constraint can only be satisfied by an outdated version of the Solidity compiler. The pragma declaration should be updated accordingly. |
| Function Visibility       | Public Function            | Info     | An identified function was found to be public. It should be confirmed that this function is intended to be publicly callable.                                 |