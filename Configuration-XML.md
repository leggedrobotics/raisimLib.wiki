You can create World from configuration XML. 

# XML Schema

Note that in the following sections, **bolds** are **required** while *italics* are *optional*:
- **raisim**
    - *objectClass*: Class for objects. can instantiate 
    - *visualClass*: Class for visuals. can instantiate 
    - **world**: RaiSim World model  
        - *[params](#parameter)*: Simulation parameters
        - **[objects](#object)**: List of RaiSim object. These objects are governed by RaiSim physics.
    - *[visuals](#visual)*: List of "visual" objects that are objects for visualization-only purposes. These objects are not governed by RaiSim physics.

In XML, it is as follows:

```xml 
<raisim>
    <!-- CLASS SPECIFICATION -->    
    <objectClass>
        <!-- Object Classes: see Object Class section -->
    </objectClass>
    <visualClass>
        <!-- Visual Classes: see Visual Class section -->
    </visualClass>

    <!-- SIMULATION SPECIFICATION -->
    <world>
        <params>
            <!-- Parameter: see Parameter section -->
        </params>
        <objects>
            <!-- Objects: see Object section -->
        </objects>
    </world>

    <!--VISUALS SPECIFICATION -->
    <visuals>
        <!-- Visuals -->
    </visuals>
</raisim>
```

## Parameter

- gravity: Gravitational acceleration 
    - x (float): X-axis component of gravity (m/s<sup>2</sup>)
    - y (float): Y-axis component of gravity (m/s<sup>2</sup>)
    - z (float): Z-axis component of gravity (m/s<sup>2</sup>)
    ```xml
    <gravity x="0" y="0" z="-9.81"/>
    ```
- erp: Error reduction parameter
    - erp (float): Position-level erp 
    - erp2 (float): Velocity-level erp
    ```xml
    <erp erp="0.1" erp2="0.1"/>
    ```

## Object

An Object elements define RaiSim objects under ```raisim/world/objects```.

The following xml example creates an sphere RaiSim object named "ball" with 0.5 m radius and 1 kg mass. The position of the "ball" is set to (-1, -1, 5) and the quaternion is set to (1, 0, 0, 0) i.e. identity.

```xml
<raisim>
    ...
    <world>
        <objects>
            <sphere name="ball" radius="0.5" mass="1">
                <pos x="-1" y="-1" z="5"/>
                <quat w="1" x="0" y="0" z="0"/>
            </sphere>
        </objects>
    </world>
    ...
</raisim>
```

### Common attributes
- **name**: Name of the object.
- **mass**: Mass of the object
- *collisionGroup*: Collision Group of the object.
- *collisionMask*: Collision Mask of the object.

### Element name and individual attributes

The followings are supported object element names and corresponding attributions:

- ground: Infinite ground 2D plane 
- heightmap: Terrain heightmap
- sphere: Sphere object
    - **radius**
- box: Box object
    - **xLength**: Length of the box in x-axis (m)
    - **yLength**: Length of the box in y-axis (m)
    - **zLength**: Length of the box in z-axis (m)
- cylinder: Cylinder object
    - **radius**
    - **height**
- capsule: Capsule object
    - **radius**
    - **height**


## Visual 


# Examples 

## Heightmap
```xml
<raisim>
    <world>
        <objects>
            <heightmap name="ground" centerX="0" centerY="0" xSize="20" ySize="20" heightScale="3"
                       xSamples="50" ySamples="50" fractalOctaves="3" fractalLacunarity="2" fractalGain="0.25"/>
            <as name="anymal" urdfPath="/home/donghok/Workspace/unity/raisimUnity/Assets/Resources/objects/Resources/anymal/anymal.urdf">
                <state qpos="0 0 2 1.0 0.0 0.0 0.0 0.03 0.4 -0.8 -0.03 0.4 -0.8 0.03 -0.4 0.8 -0.03 -0.4 0.8"
                       qvel="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0"/>
            </as>
            <sphere name="ball" radius="0.5" mass="1" material="default" collisionGroup="1" collisionMask="-1">
                <pos x="-1" y="-1" z="5"/>
                <quat w="1" x="0" y="0" z="0"/>
            </sphere>
            <box name="box" xLength="1" yLength="1" zLength="1" mass="1">
                <pos x="-1" y="1" z="5"/>
                <quat w="1" x="0" y="0" z="0"/>
            </box>
            <cylinder name="cylinder" radius="0.5" height="0.5" mass="1">
                <pos x="1" y="-1" z="5"/>
                <quat w="1" x="0" y="0" z="0"/>
            </cylinder>
            <capsule name="capsule" radius="0.5" height="1" mass="1">
                <pos x="1" y="1" z="5"/>
                <quat w="1" x="0" y="0" z="0"/>
            </capsule>
        </objects>
    </world>
</raisim>
```