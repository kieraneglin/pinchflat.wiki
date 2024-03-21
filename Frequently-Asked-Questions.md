## How do I get media into Plex/Jellyfin/Kodi?

There is no explicit media center integration. Instead, Pinchflat can format the filepath and add metadata in a way that is automatically picked up by media center apps. Here's how to do that, including some best practices:

- Ensure Pinchflat's download directory is in a location that's visible to your media center app
- Set up your Media Profile
   - Create a new Media Profile and use the "Media Center" preset. That's it! Or;
   - Ensure your Media Profile is set to save content in an expected location
      - Ideally, save it in a new directory like `/shows/`
      - Must save media into different "season" folders per-year. These folders _must_ follow the format `/Season <number>/`. eg: `/Season {{ season_from_date }}/`
      - Here's a good full output path template: `/shows/{{ source_custom_name }}/Season {{ season_from_date }}/{{ season_episode_from_date }} - {{ title }}.{{ ext }}`
      - Change the other Media Profile options as you see fit, ensuring you enable everything under "Media Center Options"
- Set up your media center app to look for TV shows in the directory created above. In the example above, you'd configure it to look in the `/shows/` directory
   - NOTE: in Plex you likely want to enable `Prefer local metadata` and `Use local assets`. This is found in "TV Shows" > Manage Library > Edit > Advanced

## Can I import my existing library into Pinchflat?

This is not currently possible and is not a planned feature

## Can I download one-off videos?

Not currently but this _is_ planned. This likely won't be added for a while since the initial focus is on bulk media downloading