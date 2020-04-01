This test plan was created for issue [#37 Create Test Plan](https://github.com/slothsoft/mp4-spliterator/issues/37).



## Installation

**Precondition:** Extract the application bundle once per use case.


|   #   | Use Case               | Windows | Linux |
| :---- | ---------------------- | ------- | ----- |
|   I.1 | <ol><li>Start the application → the "Init Application" wizard should open</li><li>Click "Download" → The file field should be filed with _ext/ffmpeg_</li><li>Click "Finish" →  "Window → Preferences → ffmpeg" should now contain the above path; the application folder should contain a filled _ext/_ folder</li></ol> | [ ] | [ ] |
|   I.2 | <ol><li>Copy the _ext/_ folder of <b>I.1</b> into the application folder</li><li>Start the application → no wizard should open; _"Window → Preferences → ffmpeg"_ should now contain the path _ext/ffmpeg_</li></ol> | [ ] | [ ] |



## Video Splitting

**Precondition:** One of the "Installation" use cases was executed correctly. The application is still open.


|   #   | Use Case               | Windows | Linux |
| :---- | ---------------------- | ------- | ----- |
|   S.1 | <ol><li>Open the file _with_chapters.mp4_ via _"File → Open Video..."_ → an editor displaying the three chapters, "Zero", "One", "Two" should open</li></ol> | [ ] | [ ] |
| S.1.1 | <ol><li value="2">Click "Export Chapters Separately" → after a moment the selected folder should open with three files: "1 Zero.mp4", "2 One.mp4", "3 Two.mp4"</li></ol> | [ ] | [ ] |
| S.1.2 | <ol><li value="2">Click "Uncheck all" → all chapters should be unchecked</li><li>Click "Export Chapters Separately" → after a moment the selected folder should open without files</li></ol> | [ ] | [ ] |
| S.1.3 | <ol><li value="2">Click "Check all" → all chapters should be checked</li><li>Click "Export Chapters Separately" → after a moment the selected folder should open with three files: "1 Zero.mp4", "2 One.mp4", "3 Two.mp4"</li></ol> | [ ] | [ ] |
|   S.2 | <ol><li>Open the file _with_chapters.mp4_ via double click in the "Video Folder" view → an editor displaying the three chapters, "Zero", "One", "Two" should open</li></ol> | [ ] | [ ] |
| S.2.1 | <ol><li value="2">Select chapters "Zero and One", click "Merge chapters" → a new chapter "Zero, One" should appear with the both original chapters below it; all should be checked</li><li>Click "Export Chapters Separately" → after a moment the selected folder should open with two files: "1 Zero, One.mp4", "2 Two.mp4"</li></ol> | [ ] | [ ] |
| S.2.2 | <ol><li value="2">Select chapter "Zero, One" and click "Split chapters" → the original chapters should be listed: "Zero", "One", "Two"; all should be checked</li><li>Click "Export Chapters Separately" → after a moment the selected folder should open with three files: "1 Zero.mp4", "2 One.mp4", "3 Two.mp4"</li></ol> | [ ] | [ ] |
|   S.3 | <ol><li>Open the file _with_chapters.mp4_ via _"File → Open Video..."_ → an editor displaying the three chapters, "Zero", "One", "Two" should open</li><li>Click "Export Chapters Separately" → after a moment the selected folder should open with three files: "1 Zero.mp4", "2 One.mp4", "3 Two.mp4"</li><li>Click "Export Chapters Separately" again and choose the same folder → after a moment the selected folder should open with three additional files: "1 Zero (2).mp4", "2 One (2).mp4", "3 Two (2).mp4"</li></ol> | [ ] | [ ] |


## Other Use Cases

|   #   | Use Case               | Windows | Linux |
| :---- | ---------------------- | ------- | ----- |
|   O.1 | <ol><li>Open the help via _"Help → Help"_ → an editor displaying the help from the _docs/_ folder should open</li></ol> | [ ] | [ ] |
|   O.2 | <ol><li>Delete the _docs/_ folder</li><li>Open the help via _"Help → Help"_ → an editor displaying the help from <https://slothsoft.github.io/mp4-spliterator/> should open</li></ol> | [ ] | [ ] |
|   O.3 | <ol><li>Open the about dialog via _"Help → About..."_ → a window displaying about information should open</li></ol> | [ ] | [ ] |
