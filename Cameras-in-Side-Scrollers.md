[How Cameras in Side-Scrollers Work](https://www.youtube.com/watch?v=pdvCO97jOQk&t=2492s), Itay Keren, Untame, GDC’15

This lecture is GOLD. You find literary every type of camera control combined with really practical analysis.

## Summary

Here I only list some of the interesting types of camera control that may fit *Nature Geographic*. Check the video for more.

### General strategies

All of them should be considered.

- Curb camera motion - avoid bumps
- Snapping - fix camera drift within window
- Smoothing - avoid sudden velocity change
- Framing - keep important details in the frame

### Control types

- **Platform snapping, vert.** (*Super Mario World* - 10:43)
- **Physics-smoothing** - camera is a physics enabled character, constantly closing on the character’s composite target position (*Never Alone* - 17:20)
- **Zoom-to-fit** - zoom to provide close-up view of relevent (hostile?) elements (*Yoshi’s Story* - 30:08)
- **Target-focus** - camera is somewhere btw the target and the character (*Snapshot* - 24:55)
- **Cue-focus** - attractors pull the camera towards gameplay elements when in range (*Insanely Twisted Shadow Planet* - 31:08)
    - [details into ITSP camera in Shadow Planet](https://www.youtube.com/watch?v=aAKwZt3aXQM)
    - Outter ring starts to take control of the camera; once the character enters the inner ring, camera is locked to the point of interest
    - To combine cue-focus with physics smoothing, gradually turn-off camera’s velosity as it gets closer to a inner ring
    - Adding the right stick input
        - Put the camera in the middle of the two velosity influences
        - However, to avoid crazy camera movements while aiming, take the average within100 frames of the right stick input to calculate its corresponding velosity influence - responsive left stick, stable right stick
    - Cinemetic camera - same camera code applied to different target
- **Region-based-anchors** - locked to places where ‘cut scene’ happens (*Limbo* - 32:58)
    - This can be combined w/ cue-focus - simply take the middle point to 'contain’ the character within some region
- **Gesture-cues** - camera shifts to positions to emphasize/ reflect gestures (*Tombal* - 35:24)
    - Shift behind the character when climbing
    - Zoom in when hit
    - Makes character control less reponsive sometimes, but gives you drama!

## Thoughts

- How to control something like falling off a cliff?
    - Gravity serves as the vert. left stick input
    - Will adding a point of interest on the landing point give a more dramatic effect?
- How should the camera move when having double views?