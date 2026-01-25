---
layout: default
title: Deep Scanner
parent: Features
nav_order: 1
---

# Deep Scanner Technology

The **Deep Scanner** is the core of the Missing Reference Killer. Unlike simple scripts that only check the currently open scene, our scanner iterates through your entire project database.

## Scan Coverage

### 1. Scene Scanning
The scanner processes items in two passes:
- **Loaded Scenes**: Checks every GameObject in the currently active scenes.
- **Project Structure**: Iterates through all `.unity` files in your project. It opens them in **Background Additive Mode** to verify references without disturbing your workflow.

### 2. Prefab Analysis
It recursively scans every `.prefab` asset.
- **Nested Prefabs**: It drills down into nested structures to find broken overrides.
- **Missing Scripts**: Detects if the root or any child has a `Missing (Script)` component.

### 3. ScriptableObjects
Scans all `.asset` files of type `ScriptableObject`. This is critical for modern architecture (GameEvents, data containers) where references often break silently.

## Technical Details

- **Recursive Traversal**: The scanner uses a depth-first search on GameObject hierarchies.
- **SerializedObject Iterator**: We utilize Unity's `SerializedObject` API to inspect properties at a low level, ensuring we catch references that `GetComponent()` might miss.
- **AssetDatabase Integration**: Uses `AssetDatabase.FindAssets` to ensure no file is left unchecked.

> [!NOTE]
> **Performance**: Scanning is optimized to be fast, but large projects (50GB+) may see a progress bar for a few seconds. This is normal as we are validating thousands of objects.
