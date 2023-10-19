## Epic Visualization studio guide
 -https://dev.epicgames.com/community/learning/paths/XRe/unreal-engine-virtual-production-visualization-guide

## Tasks

- review pipeline workflow from UE to Disguise

## Read More About

- free complete sample projects from Epic learning center (ICVFX Production Test, City Sample)
- Augmented Reality for classroom

## Resources

- Presentations
  - [introduction to VP](<https://www.unrealengine.com/en-US/explainers/virtual-production/what-is-virtual-production>)
  - [introduction to filmmaking in UE](<https://www.unrealengine.com/en-US/explainers/virtual-production/how-to-get-started-with-unreal-engine-for-filmmakers>)  
  - [introduction to Broadcast Cinematics](<https://www.unrealengine.com/en-US/explainers/broadcast-and-live-events/what-are-broadcast-cinematics>)
  - [MetaHuman Animator announcement and demo](<https://www.unrealengine.com/en-US/blog/delivering-high-quality-facial-animation-in-minutes-metahuman-animator-is-now-available>)

- Technical Docs
  - [ICVFX overview from UE doc](<https://docs.unrealengine.com/5.3/en-US/in-camera-vfx-overview-in-unreal-engine/>)
  - [VP Toolset guideline](<https://cdn2.unrealengine.com/media-entertainment-toolset-05f8e6d2bdec.pdf>)  

- Tutorials
  - [UE Course for filmmaker](<https://dev.epicgames.com/community/learning/courses/J61/independent-filmmaking-with-unreal-engine/zGZ/unreal-engine-the-idea>)  

- Software
  - [Live Link Face UE doc](https://docs.unrealengine.com/5.3/en-US/recording-face-animation-on-ios-device-in-unreal-engine/)  
  - [Android compatible facial tracking software](<https://github.com/justdark/UE_Android_LiveLink>)

## Notes

Use `TwinMotion` for initial concept and previs of environment (building and landscape).  
Use `RealityCapture` to generate 3d model from pictures taken from phone using RealityCapture mobile app.  
Marketplace grouping ArtStation, MegaScan and Epic MarketPlace : [Fab](<https://www.fab.com/>)  

The `MetaHuman Animator` framework can be supplemented with plugin to support facial tracking from smartphones or stereo helmet-mounted camera systems (HMC).  
The iPhone devices must have ARKit capabilities to use the `Live Link Face` mobile app (iPhone 12 or higher and iPad Pro with TrueDepth camera).  
Android devices can use open-source alternatives.  

PC recommended specifications to run the animator :
- Intel i9 12900, or AMD Ryzen 9 5950x (16 physical cores and up)
- NVIDIA RTX 3080, or AMD Radeon RX 6800 XT GPU (10 GB of VRAM)
- 4 GB of system memory per logical core, 64 GB minimum
- NVMe solid-state data drive
- Windows 11 64-bit (any).

### Demo

- VP : 
  - rendering results with small green screen = <https://youtu.be/lRQvi5Jc_Js?t=108>
  - alternative with green screen supplemented with projector for previs = <https://youtu.be/ZJzcO_eXqgI?t=686>
  - rendering result with small green screen and stage = <https://youtu.be/KcNaMY_oi08?t=99>
  - rendering result with large green screen = <https://youtu.be/15y7D0PYmvA?t=41>
  - light dispositive to simulate environment = <https://youtu.be/Gi5iX3CoEeI?t=168>
- Broadcasting (same video with different showcase of results during sport broadcasting)
  - <https://youtu.be/rOe6Gw9TvJg?t=67>
  - <https://youtu.be/rOe6Gw9TvJg?t=286>
  - <https://youtu.be/rOe6Gw9TvJg?t=325>
- Animation capture : <https://youtu.be/U8G0cS8VeOk?t=45>
- Animation created entirely in the engine : <https://www.youtube.com/watch?v=Y4knNEQHRk8&ab_channel=UnrealEngine>
- Demo project available in UE : <https://youtu.be/WU0gvPcc3jQ?t=483>
- MetaHuman animation capture : <https://youtu.be/WghYEFIoaM8?t=17>
- Epic Megagrant <https://www.unrealengine.com/en-US/megagrants>
- training center
  - locator : <https://www.unrealengine.com/en-US/training-partners>
  - overview : <https://cdn2.unrealengine.com/ue-training-partner-guide-11-28-22-5b963383356d.pdf>
