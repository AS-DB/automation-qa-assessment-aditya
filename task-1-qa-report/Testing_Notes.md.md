# Testing Notes

**Candidate Name:** Aditya Das

**Application Tested:** TodoMVC React Example

**Application URL:** https://todomvc.com/examples/react/dist/

## Testing Scope

The application was tested as a lightweight open-source SaaS-style task management application.

The following scenarios were executed:

### Task Creation

* Created multiple tasks successfully.
* Tasks appeared immediately after submission.

### Validation Testing

* Empty tasks were rejected.
* Single-character tasks were rejected.
* No validation message was displayed explaining the rejection.

### Task Editing

* Existing tasks were edited successfully.

### Task Completion

* Tasks could be marked as completed.

### Task Deletion

* Tasks could be deleted successfully.
* No confirmation dialog was displayed before deletion.

### Long Text Testing

* Extremely long task names were accepted.
* Long text wrapped across multiple lines.
* The delete control visually overlapped the task content.

### Special Character Testing

* Special-character-only tasks were accepted.

### Accessibility Testing

* Basic keyboard navigation worked.
* Accessibility support appeared limited for some controls.

### Performance Testing

* Multiple tasks were created successfully.
* No noticeable performance issues were observed during testing.
