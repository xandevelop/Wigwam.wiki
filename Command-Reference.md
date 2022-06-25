# Parameter Types
| Type | Notes |
| ---- | ----- |
| Target | A HTML element that can be interacted with. Should be either a strategy and path (like xpath=somepath or id=elemid) or a control reference (like ${MyControl}). |
| Text   | A plain text string with no special interpretation.  May include variables. |
| Directory | A file directory on disk.  May be relative or absolute. |
| Variable Name | The name of a variable that has been set.  May be in brackets or not, but will be emitted without. |
| Time | An amount of time, specified in ms (so 1000 = 1 second), typically used for specifying wait times |
| Number | A whole number expressed with digits 0-9 and no decimal places |

#Command Reference
## General Instruction Commands

| Command          | Parameter 1   | Parameter 2 | Notes |
| -------          | -----------   | ----------- | ----- |
| Echo             | Text          |             | Print text to console |
| Speak            | Text          | Directory   | Reads the given text out loud, saving an audio recording to the given directory for use in presentations.  Not supported in all implementations. |
| Screenshot       | Directory     |             | Take a screenshot of the current screen and saves it to the given directory. Not supported in all implementations. |
| Highlight        | Target        | Time        | Highlight the given element on the screen for an optional amount of time |
| Unhighlight      | Target        |             | Turn highlight off for the given element |
| Start Timer      | Variable Name |             | Start a timer and store how long it has been running into the given variable |
| Stop Timer       | Variable Name |             | Stop a given timer |
| Add Selection    | Target        | Text        | Add a selection of options to a multi-select control |
| Check            | Target        |             | Checks a radio button or checkbox control |
| Close            |
| Edit Content     |
| Execute Script   |
| Open             |
| Pause            |
| Remove Selection |
| Run Script       |
| Select           |
| Select Frame     |
| Select Window    |
| Set Speed        |
| Set Window Size  |
| Submit           |
| Uncheck          |

## Mouse
| Command | Parameter 1 | Parameter 2 | Notes |
| ------- | ----------- | ----------- | ----- |
| Click   | Target      |             | Single click on the specified target element |
| Click at |
| Double Click |
| Double Click At |
| Mouse Down |
| Mouse Down At |
| Mouse Move At |
| Mouse Out |
| Mouse Over |
| Mouse Up |
| Mouse Up At |
| Drag and Drop to object |

## Keyboard
| Command | Parameter 1 | Parameter 2 | Notes |
| ------- | ----------- | ----------- | ----- |
| Type |
| Send Keys |

## Prompts
| Command | Parameter 1 | Parameter 2 | Notes |
| ------- | ----------- | ----------- | ----- |
| Choose cancel on current confirmation        | 
| Choose Cancel on next confirmation        |
| Choose cancel on current prompt        |    
| Choose cancel on next prompt        |       
| Answer on visible prompt |
| Choose cancel on visible prompt |
| Choose cancel on visible confirmation | 
| Choose ok on visible confirmation | 

## Control Flow
| Command | Parameter 1 | Parameter 2 | Notes |
| ------- | ----------- | ----------- | ----- |
| Repeat |                      | (Times in SIDE)
| While |
| Repeat If |
| For Each |
| If |
| Else |
| Else If |
| End |
| Do |

## Store
| Command | Parameter 1 | Parameter 2 | Notes |
| ------- | ----------- | ----------- | ----- |
| Store |
| Store Attribute |
| Store Json |
| Store Text |
| Store Title |
| Store Value |
| Store Window Handle |
| Store XPath Count |

## Assert / Verify Commands
| Command | Parameter 1 | Parameter 2 | Notes |
| ------- | ----------- | ----------- | ----- |
| Verify  | Variable Name | Expected Value | |
| Assert  | Variable Name | Expected Value | |
| Assert Alert  |             |             | |
| Assert Not Alert  |             |             | |
| Assert Checked |             |             | |
| Assert Not Checked        |             |             | |
| Assert Confirmation |             |             | |
| Assert Not Confirmation |             |             | |
| Assert Editable |             |             | |
| Assert Not Editable |             |             | |
| Assert Element Present |             |             | |
| Assert Element Not Present        |             |             | |
| Assert Selected Value |             |             | |
| Assert Not Selected Value        |             |             | |
| Assert Text        |             |             | |
| Assert Not Text        |             |             | |
| Assert Prompt        |             |             | |
| Assert Not Prompt        |             |             | |
| Assert Selected Label        |             |             | |
| Assert Not Selected Label        |             |             | |
| Assert Style |
| Assert Not Style |
| Assert Title        |             |             | |
| Assert Not Title        |             |             | |
| Assert Value        |             |             | |
| Assert Not Value        |             |             | |
| Assert Timer Below | | | | Given timer needs to be below x ms

## Wait
| Command | Parameter 1 | Parameter 2 | Notes |
| ------- | ----------- | ----------- | ----- |
| Wait for element editable |
| Wait for element not editable |
| Wait for element present |
| Wait for element not present |
| Wait for element visible |
| Wait for element not visible |
