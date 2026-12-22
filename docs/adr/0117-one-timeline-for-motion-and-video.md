# 0117. One timeline for motion and video

- Status: Partly accepted
- Date: 2026-12-15
- Implemented: No
- Commits: none

## Context

Syren renders still images. Later it should render objects that move, such as a movable object that carries cameras, and video from captures such as 4K at 30 frames a second (0104). Motion makes sense without video, as stills of a moving object at chosen times. Video without motion shows the same frame again and again, so video builds on motion. Two designs, one for each, would each have their own idea of time and would have to be joined afterwards.

Neither is designed yet. The movable object that moves is not designed, and video needs measurements that do not exist yet (0095). The camera is rebuilt now (0103, 0107, 0111), and it should not have to be rebuilt again when time comes.

## Decision

Motion and video share one timeline. Whatever changes is worked out at a time on it, and a render picks times from it: every frame of a capture, every so many frames, or chosen times. Video is a way of picking times, together with what the recording does to the image. It never gets a time or frame logic of its own. Motion comes first, and video builds on it.

The camera keeps two seams for this:
- The pose of a shot is worked out in one place, so that a pose from a motion at a time can be used there.
- A pose is written to the engine by one function, so that it can later also write the poses around a frame, which Blender needs to draw motion blur.

A record (0110) already holds `frame_index` and `time_s`.

## Not confirmed yet

Decided together with the movable object, and not before:
- How motion is described, such as segments with a duration or a speed, and how they ease in and out.
- Forces and physics as a source of poses.
- Motion written to Blender as animation, so that motion blur and rolling shutter can be rendered.
- What a capture records about video, such as the time to read out the sensor and how stabilisation moves the frame.
- How the times of a render are picked, and what they are called.

## Consequences

The camera can be built now and still take motion and video later. Anyone who adds video finds that it belongs on this timeline.
