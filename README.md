# ImportsExercise

Library imports and Haiku structure manipulation with SillyStringUtils for string operations.

## Description

This contract demonstrates library usage and imports in Solidity by implementing a Haiku storage system. It uses the SillyStringUtils library to add emoji functionality to strings and showcases struct manipulation with library functions.

## Features

- **Library Usage**: SillyStringUtils library with string manipulation functions
- **Struct Storage**: Haiku struct with three lines of poetry
- **Unicode Support**: Adds shrug emoji (🤷) to strings
- **Immutable Operations**: Functions that return modified data without changing original

## Library Functions

- `shruggie(string memory _input)` - Adds 🤷 emoji to input string

## Contract Functions

- `saveHaiku(string, string, string)` - Store a three-line haiku
- `getHaiku()` - Retrieve the stored haiku
- `shruggieHaiku()` - Get haiku with 🤷 added to line3

## Deployment Instructions

1. Open [Remix IDE](https://remix.ethereum.org/)
2. Create a new file and copy-paste the contract code
3. Compile the contract using Solidity ^0.8.17
4. Deploy on **Base Sepolia Testnet**
5. Interact with the functions:
   - `saveHaiku(line1, line2, line3)` - Save your haiku
   - `getHaiku()` - View the stored haiku
   - `shruggieHaiku()` - View haiku with shrug emoji added

## Submit Exercise

[📖 Submit Imports Exercise](https://docs.base.org/learn/imports/imports-exercise)
