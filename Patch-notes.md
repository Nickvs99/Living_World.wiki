# Patch notes
### Unit test 9 Nov 2019
All functions have descriptions.  
Seed will show at the start for debugging.  
Warning and error messages will appear when something goes unexpected.  
Duplicate children and scripts will show.  

### Car navigation 28 Sep 2019
Refactored tile system. Now for each tile an empty GameObject is created. This empty objects stores all the information. The visual GameObjects then become its childs.  
Asphalt tiles got a texture based on their surrounding asphalt objects.  
Cars drive on the right side of the road.  
Cars stop when they encounter another car.  
Cars and boats react to bridge_states.  
Cars' speed limit is determined by the asphalt object they are driving on.

### Initial commit 8 Aug 2019
Generates a procedural world with a size of n x m tiles.
Each tile can consist of the following:
- Asphalt
- Bridge
- Grass
- House
- Tree
- Water

These tiles can create different areas:
- Cities
- Rivers

Boats have the ability to sail over the rivers and open bridges.  
Cars have a start to their navigation script. 