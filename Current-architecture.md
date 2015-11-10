# Goal: Get rid of the save-button

## current idea
We use a [MutationObserver](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver) to track changes in `document`. Currently, we only listen for addition of `script`-tags of type `lively4script`. If we detect such a change, we serialize the complete DOM, excluding things like console and editor content via a blacklist.

Finally, we push the serialized HTML-string to the location provided in the link-boxes. Is this good? We need the current URL, not the location from the link-boxes?!

### idea 0
We hooked into the `addScript`-Method of the `script-manager`. Every time a script was added, we represented this change in the HTML-DOM by adding a `script`-tag of type `lively4script` to the target HTML-tag with the script-text as content.