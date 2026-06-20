# AI Use Log — HydroSense-Kenya

This log records all AI-assisted programming activities carried out during this project. Every AI-generated output was reviewed, tested, and verified before being incorporated into the project.

**AI Tools Used:** Claude and ChatGPT (GPT-4)

---

## Entry 1: Problem Statement Drafting

| **Task**          | Develop the Level 1 problem statement (500-700 words)              |                          

| **Prompt**        | "Write a 600-word scientific problem statement for a smart irrigation project in Kenya. The project uses soil moisture sensors, weather data, and a water-balance model to optimize irrigation for smallholder farmers. Discuss water scarcity, climate change, and the drawbacks of schedule-based irrigation approaches."                                |

| **AI Output**     | A structured draft discussing Kenya's agricultural reliance, water scarcity challenges, and the computational perspective of the irrigation problem.                                                                                                                                                                                                       |
| **Accepted?**     | Partly              |    


| **Modifications** | Reworked the second paragraph to include accurate per-capita water figures for Kenya. Added the required water-balance equation and ET formula provided in the project brief. Removed general statements about "AI and IoT" that were outside the project's intended scope. Reduced the length from approximately 750 words to satisfy the 700-word limit. |

| **Validation**    | Compared water scarcity statistics with UNEP and Kenya Water Resources Authority reports. Confirmed that the mathematical notation aligned with the project brief.                                                                                                                                                                                         |

---

## Entry 2: Generating pytest Test Cases

| **Task**          | Create pytest test cases for the bisection, Newton-Raphson, and secant root-finding algorithms          |

| **Prompt**        | "Generate pytest test cases for three root-finding functions: bisection(f, a, b, tol), newton_raphson(f, f_prime, x0, tol), and secant(f, x0, x1, tol). Each returns a dict containing the keys 'root', 'iterations', 'error', 'converged', and 'history'. Test using f(x) = x^2 - 4 (root at 2) and f(x) = x^3 - x - 2. Include cases such as invalid brackets." |

| **AI Output**     | Generated 12 test functions covering standard root calculations, edge cases, convergence checking, and history validation.         |                                                                                                
| **Accepted?**     | Partly              |


| **Modifications** | Adjusted tolerance from 1e-8 to 1e-6 to match the default values used in our implementation. Added the `test_fewer_iterations_than_bisection` test to confirm Newton's quadratic convergence benefit. Updated import paths to match the project structure. Included an additional irrigation-related Gaussian elimination test case.                              |

| **Validation**    | Executed all tests using `pytest -v`. Confirmed that the expected roots matched known analytical results (x=2 for x²−4 and numerical verification for the x³−x−2 equation).                                                                                                                                                                                       |

---

## Entry 3: README Documentation

| **Task**          | Prepare a detailed README.md file for the project repository          |                                                                                                                                                                                                   
| **Prompt**        | "Write a comprehensive README.md for a Python scientific computing project named HydroSense-Kenya. The project contains 6 levels covering problem formulation, NumPy vectorization, numerical methods, data analysis, simulation/optimization, and testing. It uses uv for package management. Include sections covering project overview, setup instructions, folder structure, datasets, running notebooks, and executing tests." |

| **AI Output**     | Produced a structured README containing all requested sections, markdown tables, and code examples.                                                                                                                                                                             
| **Accepted?**     | Yes, with edits               |

| **Modifications** | Included the actual water-balance and ET equations used in the project. Updated the folder structure to reflect the actual repository organisation. Added team member details. Replaced general setup instructions with commands specific to uv.                                                                                                                                                                                    |
| **Validation**    | Followed the setup process in a clean environment to ensure all instructions worked correctly. Confirmed that all referenced files and directories were present.                                                                                                                                                                                                                                                                    |

---

## Entry 4: Code Documentation and Docstrings

| **Task**          | Add docstrings to numerical methods located in `src/numerical_methods.py`                                                                                                                                                                              |
| **Prompt**        | "Add NumPy-style docstrings to the following Python functions: bisection, newton_raphson, secant, trapezoidal_rule, simpsons_rule, gaussian_elimination. Each docstring should contain Parameters, Returns, and a short explanation of the algorithm." |

| **AI Output**     | Generated complete docstrings for all 6 functions, including parameter information, return descriptions, and explanations of the algorithms.                                                                                                           |
| **Accepted?**     | Yes, with edits               |


| **Modifications** | Updated incorrect convergence order explanations (bisection is O(1/2^n), not O(n)). Added the relevant mathematical formulas within each docstring. Modified parameter names to match the actual function definitions.          
                       |
| **Validation**    | Used `python -c "from src.numerical_methods import bisection; help(bisection)"` to confirm that the docstrings displayed properly. Verified mathematical explanations against lecture notes.                                                           |

---

## Entry 5: Data Cleaning Strategy


| **Task**          | Obtain recommendations for managing specific anomalies within sensor data                |

| **Prompt**        | "I have soil sensor data containing these anomalies: (1) tank_level = 9900 L when the normal range is 3400-4800, (2) pump_flow = 0.0 LPM with sensor_status = CHECK, (3) soil_moisture = 8.5% when the zone average is approximately 25%. What are suitable cleaning methods for each case within a scientific computing context?" |

| **AI Output**     | Recommended three approaches: median replacement for tank level outliers, zone median replacement for pump faults, and interpolation techniques for moisture anomalies. Suggested recording each cleaning decision.                                                                                                                
| **Accepted?**     | Yes                 |
                                                                                                                                                              |
| **Modifications** | Applied the suggested methods while improving them by implementing IQR and z-score detection functions instead of manually defined thresholds. Added a cleaning log system to automatically record each modification performed.                                                                                                    |
| **Validation**    | Compared corrected values with zone-level statistics. Confirmed that before-and-after plots (Visualization 6 in Level 4) displayed the required corrections without affecting overall data patterns.                                                                                                                               |

---

## Summary

| Metric                                   | Value                  |
| ---------------------------------------- | ---------------------- |
| Total AI-assisted tasks                  | 5                      |
| Fully accepted without changes           | 0                      |
| Accepted with modifications              | 5                      |
| Rejected                                 | 0                      |
| Lines of AI-generated code used verbatim | ~30 (test boilerplate) |
| Lines of AI-generated code modified      | ~80                    |
| Total project lines of code              | ~1500+                 |

**Conclusion:** AI tools were used as development support for documentation, test generation, and exploring possible data-cleaning methods. All numerical methods, simulation logic, optimization procedures, and scientific analysis were developed and verified by the team. No AI-generated code was included without first being reviewed and tested.
