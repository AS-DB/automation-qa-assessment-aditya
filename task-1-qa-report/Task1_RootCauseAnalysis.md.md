# Root Cause Analysis

**Candidate Name:** Aditya Das

## Selected Issue

QA-01 – Long Task Titles Overlap UI Controls

## Problem Summary

When a task is created using a very long title, the task text wraps across multiple lines and begins to interfere with the positioning of the delete control. This reduces readability and creates a poor user experience.

## Impact

Users may find it difficult to read task content or interact with controls when task titles become excessively long. The issue becomes more noticeable on smaller screens.

## Likely Root Cause

The task item layout does not properly handle long text content. The styling appears to allow text wrapping but does not reserve enough space for the delete control.

## Technical Explanation

The task container likely relies on a flex or inline layout where long content expands beyond the intended design boundaries. Missing overflow handling, word-break rules, or spacing constraints can cause controls to overlap task content.

## Proposed Fix

* Apply proper word wrapping rules.
* Reserve dedicated space for action controls.
* Use responsive layout techniques.
* Test the interface across different screen sizes.

## Verification Steps

1. Create tasks with increasingly long titles.
2. Verify text wraps correctly.
3. Verify controls remain visible and accessible.
4. Test on desktop and mobile screen sizes.
5. Confirm that no overlap occurs after the fix.
