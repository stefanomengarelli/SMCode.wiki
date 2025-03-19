# SMMiniMax Class Documentation

## Overview

The `SMMiniMax` class implements the Minimax and Negamax algorithms, which are commonly used in decision-making and game theory. This class is part of the `SMFrontSystem` namespace and relies on the `SMCode` system for various utility functions.

## Properties

### `Iterations`
- **Type:** `int`
- **Description:** Gets or sets the current iteration count of the algorithm.

### `MaxIterations`
- **Type:** `int`
- **Description:** Gets or sets the maximum number of iterations allowed. Default is `int.MaxValue`.

### `Result`
- **Type:** `SMNode`
- **Description:** Gets or sets the result node of the algorithm.

## Constructor

### `SMMiniMax(SMCode _SM = null)`
- **Description:** Initializes a new instance of the `SMMiniMax` class.
- **Parameters:**
  - `_SM`: An optional instance of `SMCode`. If not provided, a new instance is created.

## Methods

### `Minimax(SMNode _Node, int _Depth, bool _Maximizing, SMOnHeuristicNodeValue _OnMinimaxNode = null)`
- **Description:** Solves the minimax tree starting from the specified node.
- **Parameters:**
  - `_Node`: The starting node of the minimax tree.
  - `_Depth`: The depth to which the tree should be explored.
  - `_Maximizing`: A boolean indicating whether to maximize or minimize the heuristic value.
  - `_OnMinimaxNode`: An optional delegate for calculating the heuristic value of a node.
- **Returns:** The heuristic value of the best move.

### `MinimaxSolve(SMNode _Node, int _Depth, bool _Maximizing)`
- **Description:** Recursively solves the minimax tree.
- **Parameters:**
  - `_Node`: The current node in the minimax tree.
  - `_Depth`: The remaining depth to explore.
  - `_Maximizing`: A boolean indicating whether to maximize or minimize the heuristic value.
- **Returns:** The heuristic value of the best move.

### `Negamax(SMNode _Node, int _Depth, int _Alpha, int _Beta, SMOnHeuristicNodeValue _OnMinimaxNode = null)`
- **Description:** Solves the negamax tree starting from the specified node.
- **Parameters:**
  - `_Node`: The starting node of the negamax tree.
  - `_Depth`: The depth to which the tree should be explored.
  - `_Alpha`: The alpha value for alpha-beta pruning.
  - `_Beta`: The beta value for alpha-beta pruning.
  - `_OnMinimaxNode`: An optional delegate for calculating the heuristic value of a node.
- **Returns:** The heuristic value of the best move.

### `NegamaxSolve(SMNode _Node, int _Depth, int _Alpha, int _Beta)`
- **Description:** Recursively solves the negamax tree.
- **Parameters:**
  - `_Node`: The current node in the negamax tree.
  - `_Depth`: The remaining depth to explore.
  - `_Alpha`: The alpha value for alpha-beta pruning.
  - `_Beta`: The beta value for alpha-beta pruning.
- **Returns:** The heuristic value of the best move.

## Delegates

### `SMOnHeuristicNodeValue`
- **Description:** Delegate for calculating the heuristic value of a node.
- **Parameters:**
  - `_Node`: The node for which the heuristic value is to be calculated.
- **Returns:** The heuristic value as an integer.

## Events

### `OnHeuristicNodeValue`
- **Description:** Event triggered when the algorithm needs to calculate the heuristic value of a node.

## Exceptions

### `Exception`
- **Description:** Thrown when the maximum number of iterations is reached during the execution of the Minimax or Negamax algorithms.

## Usage Example
