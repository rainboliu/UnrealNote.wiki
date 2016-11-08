# Use Cascaded Shadows  
##### Step 1. Enable Combined Static and CSM(Cascaded Shadow Maps) Shadowing  
        Project Settings -> Engine -> Rendering -> Mobile -> Enable Combined Static and CSM Shadowing  
##### Step 2. Add a Directional Light  
        Ensure that the **Mobility** setting has been set to **Stationary**   
##### Step 3. Adjust properties of Cascaded Shadows Maps  
        Directional Light -> Details -> Cascaded Shadow Maps: 
          - Dynamic Shadow Distance Stationary Light: 2000  
          - Num Dynamic Shadows Cascades: 1  
          - Inset Shadows For Movable Objects: False  
##### Step 4. Receive Shadows  
        - Select any Static Meshes you want to receive CSM  
        - In the **Detail** Panel under the **Mobile** Section, enable the option: 
          **Receive Combined Static and CSM Shadows from Stationary Lights**  
##### Step 5. Preview  
        Main Toolbar -> Play Mode -> Mobile Preview/Standlone Game -> Play