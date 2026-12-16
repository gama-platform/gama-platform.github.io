---
title: "Errors View"
---


With **Show execution errors** enabled (the default), GAMA opens the **Errors** view when the current experiment reports a runtime error or warning. Each entry shows its cycle and message; expanded entries provide the affected agent or agents, when available, and model context. Errors appear in red and warnings in orange. Their colors can be changed in the **Runtime errors** group on the **Execution** preferences page.

An entry initially shows the cycle and message. Equivalent reports raised by several agents are grouped together. Expand the entry to see the affected agent or agents, when available, and the model context. For example, this error occurs during experiment initialization, so its collapsed entry shows the cycle and message without an agent name:

    Cycle 0: Division by zero

Click a context line to open the model and highlight the corresponding statement. With **Stop simulation at first error** and **Show errors in editors** enabled, GAMA also opens the source automatically when the first error is reported.

![The Errors view shows the collapsed cycle-zero Division by zero entry beside the source statement selected in the editor.](/resources/images/runningExperiments/errors_view_div0.png)

Accessing an attribute through an agent variable whose value is `nil` produces a warning. This example tries to read `target.label`; the Errors view identifies `label` and explains that the target agent is nil:

    Cycle 0: Cannot evaluate label as the target agent is nil

Check that an agent variable is not `nil` before reading its attributes.

![The Errors view shows the cycle-zero nil-agent warning in orange beside the selected source line that reads an attribute from nil.](/resources/images/runningExperiments/errors_view_nilagent.png)
