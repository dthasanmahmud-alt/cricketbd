STADIUM CRICKET 3D — USER ASSET PACKAGE

Files:
- stadium_cricket_3d_user_assets.html : game entry point
- assets/mannequin-man.glb            : user's rigged GLB, loaded by Babylon.js
- assets/Cosindra_cricket_bowl_take5.fbx : user's bowling motion-capture source

Run:
1. Keep the HTML file and the assets folder together.
2. Serve this folder from a local web server or upload the whole folder to a static web host.
3. Open stadium_cricket_3d_user_assets.html in a modern browser.
   Opening the HTML directly as file:// may block loading the GLB due to browser security.

Animation notes:
- The GLB is inspected as glTF 2.0 with one 65-joint skin and animation groups:
  Idle, Walk, Run, Crouch, Punch, etc.
- The game loads the local GLB and creates separate actor instances with their own animation groups.
- The FBX is included as the user's source mocap file, but is NOT yet played by Babylon.js.
  Babylon.js' standard loader supports glTF/GLB, not FBX. Convert the FBX to GLB and retarget
  its skeleton to the mannequin GLB before integrating it as a true bowling mocap clip.
- The available GLB Punch clip is a generic punch animation, not a cricket batting mocap clip.
