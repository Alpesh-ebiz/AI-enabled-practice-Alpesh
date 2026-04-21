# Brief

We are asked to implement a feature in github pull request. We want to add "Waiting on" section where we are showing why PR is still open or why it is not merged yet. e.g. if PR is still in review then we show something like "Reviews Requested (Mohit, Nikhil)" label with some color indication. if there is no any review requested and PR hasn't any comments to resolve then we use last 2 color indication. This Label and color indication changes should happen through system only, no any person has ability to change from UI.

Color Indication:
- Blue = "Reviews Requested"
- Orange = "Changes Requested"
- Red = "Approved but PR has conflicts"
- Green = "Approved and ready to merge"


# Assumptions

- This Feature is available to everyone
- Color Indication is there with it.