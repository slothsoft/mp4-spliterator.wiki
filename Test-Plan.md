This test plan was created for issue [#37 Create Test Plan](https://github.com/slothsoft/mp4-spliterator/issues/37) and partially automated in [#39 Automate Test Plan](https://github.com/slothsoft/mp4-spliterator/issues/39).

**Note:**

- 🗷 are automated tests, ☐ means the test has to be executed manually 
- file dialogs are OS resources and cannot be tested by SWTBot - so they are mocked in automated tests
   - so we should test these dialogs at least rudimentary in manual tests



## Installation

- **Precondition:** Extract the application bundle once per use case.
- **Release Test:** all are to be tested manually


|   #   | Use Case               | Windows | Linux |
| :---- | ---------------------- | ------- | ----- |
|  I.01 | **Open newly extracted application**<br><ol><li>Start the application → the "Init Application" wizard should open</li><li>Click "Download" → The file field should be filed with _ext/ffmpeg_</li><li>Click "Finish" →  _"Window → Preferences → ffmpeg"_ should now contain the above path; the application folder should contain a filled _ext/_ folder</li></ol> | ☐ | ☐ |
|  I.02 | **Open newly extracted application with ffmpeg**<br><ol><li>Copy the _ext/_ folder of <b>I.1</b> into the application folder</li><li>Start the application → no wizard should open; _"Window → Preferences → ffmpeg"_ should now contain the path _ext/ffmpeg_</li></ol> | ☐ | ☐ |



## Video Splitting

- **Precondition:** One of the "Installation" use cases was executed correctly. The application is still open.
- **Automated Test:** [VideoSplittingTest](https://github.com/slothsoft/mp4-spliterator/blob/master/de.slothsoft.mp4spliterator.testplan/src/de/slothsoft/mp4spliterator/testplan/VideoSplittingTest.java)
- **Release Test:** test S.01.a just to be sure



|   #   | Use Case               | Windows | Linux |
| :---- | ---------------------- | ------- | ----- |
|  S.01 | **Open MP4 file directly**<br><ol><li>Open the file _with_chapters.mp4_ via _"File → Open Video..."_ → an editor displaying the three chapters, "Zero", "One", "Two" should open</li></ol> | 🗷 | 🗷 |
| S.01.a | **Export chapters on default**<br><ol><li value="2">Click "Export Chapters Separately" → after a moment the selected folder should open with three files: "1 Zero.mp4", "2 One.mp4", "3 Two.mp4"</li></ol> | 🗷 | 🗷 |
| S.01.b | **Export no chapters**<br><ol><li value="2">Click "Uncheck all" → all chapters should be unchecked</li><li>Click "Export Chapters Separately" → after a moment the selected folder should open without files</li></ol> | 🗷 | 🗷 |
| S.01.c | **Export all chapters**<br><ol><li value="2">Click "Check all" → all chapters should be checked</li><li>Click "Export Chapters Separately" → after a moment the selected folder should open with three files: "1 Zero.mp4", "2 One.mp4", "3 Two.mp4"</li></ol> | 🗷 | 🗷 |
|  S.02 | **Open MP4 file from view**<br><ol><li>Open the file _with_chapters.mp4_ via double click in the "Video Folder" view → an editor displaying the three chapters, "Zero", "One", "Two" should open</li></ol> | 🗷 | 🗷 |
| S.02.a | **Export merged chapter**<br><ol><li value="2">Select chapters "Zero and One", click "Merge chapters" → a new chapter "Zero, One" should appear with the both original chapters below it; all should be checked</li><li>Click "Export Chapters Separately" → after a moment the selected folder should open with two files: "1 Zero, One.mp4", "2 Two.mp4"</li></ol> | 🗷 | 🗷 |
| S.02.b | **Export split chapters**<br><ol><li value="2">Select chapter "Zero, One" and click "Split chapters" → the original chapters should be listed: "Zero", "One", "Two"; all should be checked</li><li>Click "Export Chapters Separately" → after a moment the selected folder should open with three files: "1 Zero.mp4", "2 One.mp4", "3 Two.mp4"</li></ol> | 🗷 | 🗷 |
|  S.03 | **Export chapters twice**<br><ol><li>Open the file _with_chapters.mp4_ via _"File → Open Video..."_ → an editor displaying the three chapters, "Zero", "One", "Two" should open</li><li>Click "Export Chapters Separately" → after a moment the selected folder should open with three files: "1 Zero.mp4", "2 One.mp4", "3 Two.mp4"</li><li>Click "Export Chapters Separately" again and choose the same folder → after a moment the selected folder should open with three additional files: "1 Zero (2).mp4", "2 One (2).mp4", "3 Two (2).mp4"</li></ol> | 🗷 | 🗷 |



## Preferences

- **Precondition:** One of the "Installation" use cases was executed correctly. The application is still open.
- **Automated Test:** [PreferencesTest](https://github.com/slothsoft/mp4-spliterator/blob/master/de.slothsoft.mp4spliterator.testplan/src/de/slothsoft/mp4spliterator/testplan/PreferencesTest.java)
- **Release Test:** no additional testing necessary


|   #   | Use Case               | Windows | Linux |
| :---- | ---------------------- | ------- | ----- |
|  P.01 | **Change video folder**<br><ol><li>Open the preferences via _"Window → Preferences → General"_ → the preference page gets opened</li><li>Replace the file path of "Video Folder"</li><li>Click "Apply and Close" → the preference window closes and the view "Video Folder" displays the new folder</li></ol> | 🗷 | 🗷 |



## Other Use Cases

- **Precondition:** One of the "Installation" use cases was executed correctly. The application is still open.
- **Automated Test:** [OtherTest](https://github.com/slothsoft/mp4-spliterator/blob/master/de.slothsoft.mp4spliterator.testplan/src/de/slothsoft/mp4spliterator/testplan/OtherTest.java)


|   #   | Use Case               | Windows | Linux |
| :---- | ---------------------- | ------- | ----- |
|  O.01 | **Open help**<br><ol><li>Open the help via _"Help → Help"_ → an editor displaying the help from the _docs/_ folder should open</li></ol> | 🗷 | 🗷 |
|  O.02 | **Open online help**<br><ol><li>Delete the _docs/_ folder</li><li>Open the help via _"Help → Help"_ → an editor displaying the help from <https://slothsoft.github.io/mp4-spliterator/> should open</li></ol> | 🗷 | 🗷 |
|  O.03 | **Open about dialog**<br><ol><li>Open the about dialog via _"Help → About..."_ → a window displaying about information should open</li></ol> | 🗷 |🗷  |
