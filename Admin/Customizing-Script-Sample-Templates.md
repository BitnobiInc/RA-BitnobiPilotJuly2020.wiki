The Script element in the Bitnobi Workflow Editor has a button labelled "Sample Template".
Pressing this button populates the editor pane with some sample code that is appropriate for the language selected (currently Python or R).
This sample code can be customized for your Bitnobi installation by editing the appropriate file on your Bitnobi server.
This requires operator access to the Bitnobi server through SSH. 

### Sample Template files
The sample template files are located in a sub-directory under `~/ra-bitnobi`:
```
External/templates/
├── Python
│   └── sampleTemplate.py
└── R
    └── sampleTemplate.R
```

If you connect to the Bitnobi server through SSH, you can edit these files with an editor like `vi`.
As soon as your file edits are saved, Bitnobi will start using the new sample templates. 
There is no need to restart Bitnobi for this to take effect.