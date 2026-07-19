# obs-setup



## Feldenkrais setup (with an audio-playbook)

1. Create new scene, call it "Feldenkrais"

2. Add "Media" (check "local file")

3. Add source "Droidcam OBS"
     * Its super important to make the "Droidcam OBS" source a "shared" source (between multiple scenes), there can only exist one global Droidcam source. If you add multiple different (not shared) Droidcam sources, one droidcam source will work the others will be kept black
  



## Musikunterricht setup

Consists of **2 scenes** ("Phone for Virtual Camera" and "Screen for Zoom Recording")

1. Create new scene "Phone for Virtual Camera"
     * Add source Droidcam OBS (**needs** to be existing source)
     * Configure the OBS builtin "virtual camera" to use our newly created scene "Phone for Virtual Camera"
     * If you need to flip anything, flip the "Phone for Virtual Camera" scene
2. Create new scene "Screen for Zoom Recording"
     * Add source "macOS Screen Capture" (Choose "Display Capture" / "Built in Retina Display")
     * Don't add the "macOS Audio Capture" (you only want to hear the music teachers audio, not yours)

Keep in mind that OBS records only that scene that is currently **active**. This is **important** to keep in mind!!!

Also keep in mind that you need to fullscreen the Zoom app if you want to record it.



## Help

* The sources sometimes dont fill out the layout panel. Press Ctrl + F to make them fill the whole layout
* You may have to enable alot of permissions in the macOS "System Settings"

