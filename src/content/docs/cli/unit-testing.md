---
title: Unit Testing
description: Generate unit tests for Solidity contracts.
sidebar:
  order: 10
---

Welcome to the **Olympix Unit Test Generator** documentation! This guide will walk you through how to automatically generate unit tests for your Solidity smart contracts using the Olympix CLI. Follow these steps to set up your environment and get started.

---

## Overview

The Olympix Unit Test Generator works with **Foundry** (and **Hardhat** via `--hardhat`) projects to automatically generate unit tests and improve branch and line coverage for your contracts. For mutation testing, see the [Mutation Testing guide](/cli/mutation-testing/).

:::tip
Running the test generator consumes Olympix credits. The credit usage details will be included in the email with your test results.
:::

---

## Prerequisites

Before running the generator, ensure you have completed the following:

:::note[Forge Configuration]
- Verify that your Forge remappings are correctly set up for your project.  
- [Learn more about Forge remappings](https://book.getfoundry.sh/projects/dependencies#remapping-dependencies).
:::

---

## Step-by-Step Guide

### 1. Ensure Your Forge Remappings Are Accurate

Your project must compile successfully with Forge. Double-check your remappings in the project configuration to avoid any compilation issues.

### 2. Create `OlympixUnitTest.sol` *(optional with `--no-scaffold`)*

By default, a base contract file named **`OlympixUnitTest.sol`** in your Foundry test directory tells the generator which contracts to target and how to initialize them. If you prefer to generate source-derived tests without creating a scaffold, pass **`--no-scaffold`** to `olympix generate-unit-tests`.
   
:::note[Action Required]
Copy and paste the following content into `OlympixUnitTest.sol` to set up the foundation for your tests.
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;
abstract contract OlympixUnitTest {
    constructor(string memory _name) {}
}

```
:::

### 3. Create Your Unit Test Skeleton

For each contract you wish to test, create a unit test file that adheres to the Forge naming convention:  
**`<contractName>.t.sol`**

Your test skeleton should:
- Import the contract you intend to test
- Import the `OlympixUnitTest` contract from `OlympixUnitTest.sol`
- Define any required state variables
- Include a `setUp()` function to initialize the testing environment.
- Any helper functions/example tests that you want the test generator to build off of.

:::note
Good tests require a good setup function, which correctly initializes all relevant smart contracts.
:::

Example unit test skeleton
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import "forge-std/Test.sol";
import "../contracts/MyContract.sol";       // Adjust the path as needed
import "./OlympixUnitTest.sol";

contract MyContractTest is Test, OlympixUnitTest("MyContract") {
    MyContract public myContract;

    // setUp() is run before each test
    function setUp() public {
        myContract = new MyContract();
    }

    // Example test function
    function testExample() public {
        uint expected = 42;
        uint actual = myContract.someFunction();
        assertEq(actual, expected);
    }
}

```

For a detailed example, check out this [YouTube tutorial](https://youtu.be/x7Apoq2PgT0).

### 4. Run the Unit Test Generator

Navigate to the root folder of your Solidity project and execute the following command in your terminal:

```bash
olympix generate-unit-tests -w .
```

Common options:

- `-p, --path <file>` — target specific Solidity file(s) (repeatable)
- `-tp, --tests-path <dir>` — path to test files (repeatable)
- `--no-scaffold` — ignore `OlympixUnitTest` scaffolding and generate source-derived tests
- `--hardhat` — force Hardhat framework detection
- `--list` — list available contracts as JSON and exit
- `-ca, --confirm-all` — confirm all interactive prompts automatically
- `-ext, --extension <ext>` — include additional file extensions (repeatable)

This command launches an interactive mode where you can select the contracts for which unit tests should be generated. You can also use `olympix unit-testing` to list past runs, reconnect to completed sessions, and download the generated `.t.sol` files directly into your workspace (in addition to receiving them by email).

:::note[What to Expect]
- **Email Notification:** You will receive an email containing all the generated unit tests along with statistics.
- **Credit Consumption:** Remember, using this feature consumes Olympix credits.
:::

### 5. Review and Utilize the Results
Once you receive the email:<br>

- **Examine** the generated unit tests.<br>
- **Integrate** them into your project.<br>
- **Iterate** on the tests as needed to improve coverage.

---

:::tip[Including env variables]
We provide the ability to pass environment variables with your solidity files. If you would like to provide `RPC URLs`, `API keys`, `private keys`, etc. You can do so by using the `-env` flag which will read these parameters from your `.env` file. You can also specify a custom filepath for your `env` file using the `--env-file` flag.
Refer here for format guidelines: `https://book.getfoundry.sh/cheatcodes/env-string`.

Note: If you do require passing `env variables` for your `forge` run, this is the recommended way to do it. We encrypt all communication of this file with an extra layer of RSA on top of the regular encryption.
:::


## Need Help?

If you encounter any issues or have questions, feel free to reach out:

**Email:** [contact@olympix.ai](mailto:contact@olympix.ai)

Happy testing!
