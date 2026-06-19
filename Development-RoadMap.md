**Welcome to the roadmap of WordFlow-Tracker plugin!**

## Planned Features
- [ ] A visualized view for statistics analysis that can be used anywhere in note like dataview. 

## Known Issues
- [ ] (**Unplanned**) Hover edits will not be tracked nor recorded at all. 
    - not planned to fix as the API is not provided by Obsidian
- [ ] (**Unplanned**) False positive console error "Uncaught (in promise) RangeError: Field is not present in this state at e.field()" 
    - not planned to fix as this error reporting function provided by Obsidian will not allow hidden field to pass

## Completed Features
### Recorder options
- [x] Global timer that will track the reading time, and record to the notes separately. (see 1.5.0) 
- [x] dynamic note folder (thanks to [@Moyf](https://github.com/Moyf)) (see 1.2.3)
- [x] Multiple recorders to allow recording metadata and to custom places, and to both daily note and weekly note at the same time. (see 1.2.0)

### Recording contents
- [x] Record to metadata (see 1.1.1)
- [x] record to custom places of periodic note, rather than to the end. (see 1.1.0)

### Regular expressions
- [x] Option ${readTime} to record reading time per note, and ${totalReadTime} for total reading time.(see 1.5.0)
    - [x] ${readEditTime} to combine reading time + editing time per note.
    - [x] ${totalTime} to combine reading total time + editing total time per note.
- [x] Option to record focused editing time(in table/list) and total editing time (in yaml) ([Issue 2](https://github.com/LeCheenaX/WordFlow-Tracker/issues/2)). (see 1.4.0)
- [x] Option to record note title, which can be used as an alias for note path ([Issue 4](https://github.com/LeCheenaX/WordFlow-Tracker/issues/4)). (see 1.4.0)

~-[ ]Option to smart recognize which changes have been made per note. For example: "Add heading 'new heading', delete 30 words. "~ (canceled)
- [x] Additional svg style recording instead of string (see 1.3.0)
- [x] Option to record the deleted words, added words, changed words. (changedWords = added words - deleted words, by contrast, editedWords = added + deleted. ) (see 1.3.0)

### Display
- [x] Side bar widget to display timer and other stats (see 1.5.0)
    - [x] option to switch on current note or today's total(including stats you are editing that haven't been recorded)
- [x] Custom Status Bar contents (see 1.6.0)
- [x] Heatmap calendar support (see 2.0.0).
- [x] Statistics analyzation report(graph, diagram, etc) to visualize your focused time, edited words and edits. 
    - [x] Support on per note basis and per tag basis (see 1.7.0)

### AI Integration
- [x] Option to introduce AI to recoginze the changes made per note(see 2.0.0). 

### Miscellaneous
- [x] Filter files with 0 edits or 0 modified words. (see 1.1.0)
- [x] Option to exclude folders or files ([Issue 7](https://github.com/LeCheenaX/WordFlow-Tracker/issues/7)). (see 1.5.3)
- [x] Chinese settings. (see 1.6.0)

## Fixed Issues
- [x] Bullet List recording is not functioning (see 1.0.3)
- [x] The docWords property may not be updated correctly, if a recording is triggererd too quickly, after switching to the other note ([Issue 8](https://github.com/LeCheenaX/WordFlow-Tracker/issues/8)). (see 1.5.3)
- [x] The DocTracker will also track the data(table, list, metadata) updated by Recorder, when the periodic note is on focus and a recording is triggered. 
    - temporary workaround: use the excluding feature to avoid undesirable recording data. 