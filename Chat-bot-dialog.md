# Dialog

### There are three pieces of chatbot JSON logic
- `bot-dialog` has linked conversation pieces (saying).
- `bot-listeners` are watchwords that can trigger `bot-dialog` pieces (listening).
- `bot-functions` list call methods to perform actions (doing).

### JSON Logic example

```
"intro": {          - {object} Name of dialog piece
    "question":     - {string} What chat bot is saying
    "answer": {
        "yes":      - {object} Piece of dialog to be called when replying, 'yes'
        "no":       - {object} Piece of dialog to be called when replying, 'no'
        "input":    - {string} Data for chat bot to handle
    },
    "function":     - {function} Method to call
    "listeners":    - {string} words chat bot is always listening for
}
```
