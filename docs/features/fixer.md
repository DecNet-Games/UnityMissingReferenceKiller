---
layout: default
title: Safe Fixer
parent: Features
nav_order: 3
---

# Safe Fixer & Undo System

We understand that bulk-editing a project can be scary. That's why **Unity Missing Reference Killer** is built with "Safety First" architecture.

## Fix Types

### 1. Missing Script Removal (Red)
- **Problem**: A GameObject has a component that no longer exists in the project.
- **Fix**: The tool calls `GameObjectUtility.RemoveMonoBehavioursWithMissingScript`.
- **Safety**: Fully undoable.

### 2. Null Reference Clearing (Yellow)
- **Problem**: A field has a reference ID that points to a deleted asset (the "Missing" state).
- **Fix**: The tool sets the property value to `null`, removing the "Missing" error state.
- **Safety**: Uses `Undo.RecordObject` before modifying any property.

## Undo Integration

Every action taken by the tool is registered with Unity's global Undo system.

- **Batch Undo**: If you fix 50 objects at once, they are grouped into a single Undo operation. Press `Ctrl+Z` once to revert all of them.
- **Non-Destructive**: We never delete assets or files. We only modify serialized data within Scenes and Prefabs.

> [!WARNING]
> While the tool is safe, we always recommend using version control (Git, PlasticSCM) before performing bulk operations on large projects.
