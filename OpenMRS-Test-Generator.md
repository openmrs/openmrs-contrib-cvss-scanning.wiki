# Test Generator

The test generator is a proposed end-to-end solution to writing vulnerability scanning tests for the [vulnerability dashboard](https://security-dashboard.openmrs.org/).

## Proposed Interface / Steps

1. The user will be given some choices on which testing categories to choose from.
2. Once a decision is made, they will be given a pregenerated list of options for the scenario.
	1. They will select a given scenario, or choose to write their own.
3. Then, they will fill out the Given, When, and Then steps.
     1. Either writing their own, or selecting one from a previous test.
     2. The previous steps will be searchable.
4. The scenario and steps will be added to the appropriate feature file.
5. A new python file will be generated and scaffolded with the unshared step decorators and empty functions.
6. The python file functions will be filled in.

### An example of a pipeline for this interface
```
// Steps 1-3
category = choose_category()
scenario = choose_scenario(category)
steps[] = choose_or_write_steps()

// Steps 4 & 5
add_to_feature_file(category, scenario, steps)
file = generate_and_scaffold_python_file(category, scenario, steps)

// Step 6
fill_in_functions(file)
```

### Functionality

* Steps (1-3) involve user choices which will require some web app, desktop app, or CLI tool.
* Steps (4-6) can be broken into manipulation and creation of files.

## Implementation

Each step is defined without a technical implementation. This way, the system can be built by chaining functions into a pipeline. As discussed, there may be steps that partially or completely use some LLM or Generative AI model, but this aspect should not be specified in the step definition itself, but as part of the implementation.