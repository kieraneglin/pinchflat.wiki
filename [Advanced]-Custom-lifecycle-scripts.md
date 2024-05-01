> [!NOTE]  
> This feature is considered to be in alpha and may introduce breaking changes or be removed at any time without warning

> [!IMPORTANT]  
> This is advanced functionality and could easily cause Pinchflat to work unexpectedly if misused. Read this entire document (especially the Golden Rules) before writing your own scripts
>
> You must use at your own risk and no support will be provided for writing or maintaining custom scripts

## Rationale

It's common to need to notify other services when some action has completed within Pinchflat. Instead of creating an adapter for every possible service, this is a hands-off way for people to create custom scripts to suit their needs.

Essentially, you'll know if you need to use this feature.

## Golden Rules and Hot Tips

> [!IMPORTANT]  
> If you read only one section, let it be this one

These are a list of best practices when it comes to writing scripts. Pinchflat has a strict internal knowledge of where and how to store your data that can very easily be severed if using scripts incorrectly. Ultimately it's your computer and you can do what you want, but these rules will give you the best chance of success:

- This is alpha functionality that could introduce breaking changes or be removed at any time
- No support will be offered if Pinchflat works in unexpected ways due to usage of custom scripts
- You must not use custom scripts to move or delete files
  - Copying files (leaving the original intact) for the purpose of changing a filename is considered relatively safe
  - There is an exception if you create/modify a file to have the _exact_ same name as an existing file. This is playing with fire, but it may work
- Scripts are currently run synchronously relative to the event that called them. Long-running scripts are not recommended
- Scripts may not _always_ run synchronously in the future if this delay proves to be a problem. There may be a time delta between when an event happens and the script is called
- Scripts failures will be ignored and Pinchflat will continue without retrying
- A script may run multiple times for the same event. **Ensure your script behaves idempotently**
- Your container paths are different than your host paths
  - The script may think an object is stored at `/foo/bar/baz.mp4` (which it is from the container's perspective) but your host may see the same file at `/data/pinchflat/bar/baz.mp4`. Your script may need to account for this

## Usage

On app boot, a file is created at `<pinchflat config directory>/extras/user-scripts/lifecycle`. This singular script is called every time an event takes place and must contain logic to delegate based on event type.

> [!TIP]
> Set the `LOG_LEVEL` environment variable to `debug` so your script's status code and output will show up in the logs

This `lifecycle` file can either use bash or Python 3. `jq` has been installed in the container to help with parsing. The script is called with 2 arguments: the event type and a JSON representation of relevant data for that event (usually this is the JSON that represents a database record).

At current there are two events - `media_downloaded` and `media_deleted`. It's likely I'll forget to update this document if new events get added so it's always worth checking out `lib/pinchflat/lifecycle/user_scripts/command_runner.ex` to see the latest. Look for a line that starts with `@event_types` and that'll tell you what's available!

### Example Bash Script

```bash
#!/bin/bash

EVENT_TYPE=$1
EVENT_DATA=$2

echo "Script called with event type '$EVENT_TYPE' and a record ID #$(echo $EVENT_DATA | jq -r '.id')"
```

### Example Python Script

```python
#!/bin/python3

import sys
import json

event_type = sys.argv[1]
event_data = json.loads(sys.argv[2])

print("Script called with event type '{}' and an ID #{}".format(event_type, event_data["id"]))
```

### Testing Your Script

It can be a pain to test your script since you need to trigger a download or deletion each time. Here are some rough guidelines to help with testing:

- Have at least one piece of media downloaded in Pinchflat
- Edit the `lifecycle` script to have this contents:
```bash
#!/bin/bash

EVENT_TYPE=$1
EVENT_DATA=$2

echo $EVENT_DATA >/tmp/example.json
echo "Data for '$EVENT_TYPE' saved to /tmp/example.json"
```
- In Pinchflat, find a piece of media, click "Actions" in the upper right, then "Force Download"
  - If successful, this will save an example output in `/tmp/example.json` once the download completes
- Modify the `lifecycle` script to have the behaviour you actually want
- Exec into the Pinchflat container
- Run this command to test your script: `/app/tmp/extras/user-scripts/lifecycle media_downloaded "$(cat /tmp/example.json)"`