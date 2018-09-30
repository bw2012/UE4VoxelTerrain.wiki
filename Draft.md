# 1. Introduction.

This project partially based on Transvoxel™ Algorithm by Eric Lengyel http://transvoxel.org/

Transvoxel is a modified version of Marching cubes algo. I have not implenented entirely Transvoxel. Only LOD transitional patching.

Many projects are trying to make a modified voxel landscape. There are several common problems that need to be solved to create an acceptable solution.

### 1. Multitexturing (without Texture Arrays)
Developers usually use texture arrays or texture blending trough RGBA channels.

* Texture arrays are unavailable in UE4

* RGBA blending limits the number of possible textures (only 4 textures in UE4)

**How it solved in this project?**

I use separate mesh for each material with transition meshes for seams between materials. Transition mesh uses RGBA blending. It allows to use theoretically unlimited number of materials (practically 65535, unsigned short)

### 2. Seamless LOD

I use Transvoxel for create seamless LOD patches between landscape chunks with different LOD. See http://transvoxel.org/ for more info.

### 3. Networking

Unable to transfer big voxel data with UE4 replication system. I use separate port to establish connection and send voxel data without UE4 replication channel


