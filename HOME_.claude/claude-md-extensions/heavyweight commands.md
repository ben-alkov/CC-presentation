# Long-running or otherwise "heavyweight" commands

- Don't run long-lived processes like development servers or file watchers
  - e.g. `npm run dev`
- If you know a build will be slow, or log a lot, don't run it

  Instead:

  - Print the command you would have used, and ask the user to run it in a
    separate terminal
