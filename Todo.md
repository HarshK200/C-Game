### TODO:

[ ] Write a Texture sampler
	[x] finish arena allocation & arena reset and what memory allignment is?
	[x] Maybe create a AppMemory struct? which will hold AppMemory.PermanentAllocator and AppMemory.TempAllocator
	[x] File IO with arena allocation
	[x] setup stb_image
	[x] Write CreateTexture() function *yoink code from odin code*
	[x] Load texture files
	[x] Modify default.hlsl shader so it takes uv/texcoords as input'
	[x] Test the texture loading implemention and default.hlsl by sampling a texture.
		[x] Fix sRGB bug. (FIXED BY load texture as sRGB *d3d11 automatically converts sRGB -> linear, internal Texture*
		*format remain non-sRGB i.e. linear, and finally BackBuffer's RenderTargetView set as sRGB, so d3d11 automatically*
		*converts Linear -> sRGB*
		[x] Fix wonky aaa BUG texture sampling. *DON'T FORGET THE D3D11_APPEND_ALIGNED_ELEMENT when editing shaders you dumbass*
		[x] *RenderDoc is the GOAT!!!!*
	[x] Write Matrix tranformation functions in game_math.cpp *Yoink from odin code*
		[x] Look at *handmade hero video* and decide if a *glm like matrix tranformation API* is better
		or raw multiplication is better with *operator overloading
		[x] Write Mat4xMat4()
		[x] For Vec3 x Mat4 multiplications overload *operator
	[x] create camera2d with camera camera_view_matrix() function in game/camera2d.cpp
	[x] create projection matrix in utils/game_math.cpp
	[x] Write build script for git bash cause build.bat is utterly useless and slow *it takes 6 SECONDS!!!*
	[x] Use ninja for PreCompiledHeader *with ninja + PreCompiledHeader the build time is 500 ms*
	[x] Figure out how to upload uniforms to D3D11 shaders
		- Uniforms are just buffers in D3D11_CONSTANT_BUFFER you can set if they are modifiable
		by the CPU or not by setting the CPUAcessFlags
		- On the Renderer create a shader uniforms array which will have `D3D11Buffer* array`
		the buffer pointer array will be similar to Textures array on the Renderer with an
		enum used for indexing.
		- The `ID3D11Buffer* ShaderUniforms[UNIFORM_COUNT];` will be populated by the function
		`HRESULT CreateShaderUniformBuffers(); wihc calls r->Device->CreateBuffer();`
		- And then when making draw calls you can just upload uniform data to these buffers by just
		calling `r->DeviceContext->Map()`.
		NOTE(harsh): during data upload `DeviceContext->Map()` takes a `ID3D11Resource` and since
		`ID3D11Buffer` inherits `ID3D11Resource` you just put the ID3D11Buffer pointer there.
		The main data is put in `D3D11_MAPPED_SUBRESOURCE.pData` where pData is a void pointer like
		so: `void *pData;` just type cast the pointer to `FrameUniforms` or whatever uniform struct
		derefrence it and fill the values in from there.
		Make sure you call `DeviceContext->Map()` first on the `D3D11_MAPPED_SUBRESOURCE` so the
		`void*` points to allocated memory to fill in the struct.
	[x] create model matrix per entity draw call
[x] Write the player.h and player.cpp
[x] See why is the Final Render looking a little bit stretched and not as crisp as in other pixel
	art games. *STUPID FUCKINNN!!! WIN32 was the problem*
[-] *REMOVED THIS IS BAD DESGIN, Makes the renderer coupled with game which is not a good idea*
	*for scaling and other swaping renderer*
	Move the temp draw rect to draw_player() function in the draw.cpp & draw.h file

[x] **Figure out Render Commands: Game should convert relevant state to Generatic Rendering Data/Cmd_Buffer**
	i'm am mixing the game and renderer which doesn't seem right,
	so Renderer should be independent of game, don't write draw_player() or draw_world()
	**Renderer shouldn't need to know what game is neither should it traverse the game state at all!!!**,
	Write to a draw commands buffer which renderer will consume.
	Try to achieve this following model:
	```
	Process input
	 ↓
	Update Game state based on input
     ↓
	Push render commands to Render command buffer
	 ↓
	Renderer D3D11 consumers Render command buffer to render frame	
	```
	Things to seperate from Game and Renderer:
	- The Renderer should not get Game g at all, it should get get render Groups i.e. RenderCommands.
	- The Camera2D should not have `Mat4 Camera2dGetViewMatrix(Camera2d* camera)` instead the Renderer
	Should just get information it needs to create the `VIEW MATRIX` as it doesn't belong to the Game.
	[x] Render command buffer should live seperate of `renderer/d3d11` it should just live in
	`renderer/render_data.h`
[x] Figure out Sprite2d.
[x] Implement instance rendering. Use DrawIndexedInstanced()
	*NOTE: ONLY CREATE THE VERTEX BUFFER ONCE AT RENDERER INIT With a sensable maximum capacity size, like*
	*1,000 or 10,000 <----- This is the no of instance of an entity that can be drawn in one*
	*DrawInstances() call. The 10,000 DOES NOT REPRESENT the total no of entites that can be drawn per frame*
	*Because creating vertex buffer is an expensive operation*
	[x] Create a VertexBuffer with following Input layout classification flags:
	```D3D11_INPUT_PER_INSTANCE_DATA, D3D11_USAGE_DYNAMIC and D3D11_CPU_ACCESS_WRITE```
[x] Write the InputManager and figure out how to split it for cross platform
	- NOTE: maybe write win32/input.h and win32/input.cpp and implement them for each platform
	and in the main.h define what services are expected to be implemented by them like so:
	```main.h
	// PLATFORM AGNOSTIC
	enum INPUT_ACTIONS {
		MOVE_RIGHT,
		MOVE_LEFT,
		MOVE_UP,
		MOVE_DOWN,
		DODGE,
	};
	enum ACTION_STATE {
		PRESSED,
		HELD,
		RELEASED,
	};
	enum MOUSE_COORDINATES;
	
	// PLATFORM SPECIFIC
	ACTION_STATE ActionMap[INPUT_ACTION];
	struct InputManager;
	void InputPollMessage(PlatformApp* app);
	```
[x] Delta time
[x] Hot code reloading.
[x] Zoom in out for debug mode.
[x] Procdural World Generation
	[x] Generate and render 1 single Chunk.
	[x] Generate a few chunks like 3 x 3 i.e. 9 chunks.
	[x] Anchor tile to top-left as center for easier calculations.
	[x] Use a Noise Algorithm like Perline Noise or Simplex Noise.
		NOTE(harsh): Try simplex noise if its not too complex as that was also made
		perlin but is just a better and faster version of the original perlin noise.
	[x] Only render the chunks around the player (You can check for player position in TileMapQueueRender)
		and only queue the chunks around the player in a radius).
	[x] Improve procedural world generation and make it look more natural. Watch this sabastian league
		video series: https://www.youtube.com/playlist?list=PLFt_AvWsXl0eBW2EiBtl_sxmDtSgZBxB3
	[x] Decrease water patches in proceduraly generated world.
	[x] **ONLY DO ONE CONTINENT FOR MVP**Do procedural generation such that you only generate three big continents. (NOTE: generate only
	one continent and do 3 passes of noise to generation 3 contients one by one and stitch them together)
	[x] Implement a hashtable for storing a large sparse chunks of world data by following handmade hero
		day055 here: https://guide.handmadehero.org/code/day055/
	[x] Perlin noise / Open Simplex noise world generation (if Open Simplex is too complex then use perlin).
[x] Integer scaling for InternalRenderTexture to BackBuffer.
[x] Handle WindowResize (later handle this via game settings ui).
[x] Implement toggle window fullscreen.
[x] Implement LayerId Rendering.
[x] Implement Sprite Sorting for the player.
[x] Smooth pixel art camera based on this video: https://www.youtube.com/watch?v=DwVPFbDoyoc
[x] Bug: Player movement is jittery, like VERY JITTERY
	- The bug was because i was interpolating when there was no FUCKING NEED TO INTERPOLATE!!!!
	- NOTE(harsh): there is no GOD DAMN need for a interpolation_alpha cause everything moves by whole interger pixels!!!
	IF YOU INTERPOLATE THAT WILL CAUSE A GOD DMAN JITTER

[ ] Better looking tiles, drawn and dual grid tile system.
[ ] Hot texture reloading.
[ ] Figure out AnimatedSprite2d.
[ ] Setup Audio Layer (use XAudio2 built into windows 11 SDK, low to mid level API)
	- NOTE: Audio API used by Handmade hero i.e. DirectSound is long depricated Deprecated since
	the era of DirectX 8/Vista.
[ ] Add achor to the player so when calculations happen, player's feet is considered as (0, 0) not the
	body center
	OR
	Maybe just add a sprite offset that sounds simpler, so right before rendering i just add the sprite
	offset to the player position to be rendered.
**Do NOT write shader groups in RenderData that couples renderer too much with game & is bad design**
**DON'T WRITE RENDER GROUPS Either, just have RenderCommandType and have renderer sort them for**
**rendering in batches based on aforementioned RenderCommandType and a sortkey/layer for Correct**
**Render ordering and blending**
[ ] Particle system.

### Done:
[x] Setup a Basic clean Cross-platform Api Layer
[x] Open a win32 window
[x] Figure out how to get D3D11_CREATE_DEVICE_DEBUG feature working
    - Just had to install Direct3D 12 debug layers (system component) from here:
    `https://learn.microsoft.com/en-us/windows/ai/directml/dml-debug-layer#installing-the-directml-and-direct3d-12-debug-layers-system-component`
[x] Draw a triangle
[x] Draw a Quad
[x] Figure out Internal Render Resolution Upscaling
	- First Pass (Drawing to internal render texture 640x360):
		[x] Create a InternalRenderTexture size 640x360 i.e. 16:9 ratio
		by calling r->Device->CreateTexture2D()
		[x] Create (render target view) + (shader resource view) for
		the InternalRenderTexture
		[x] We draw the game to this InternalRTV

	- Second Pass (Draw the InternalRenderTexture to a RenderTargetTexture as a ShaderResourceView):
		[x] Create the point sampler in the RendererInit()
		[x] Bind the InternalTextureSRV and the PointSampler i.e. Nearest Neighbour sampler
		[x] Write the pixel shader for upscaling
[x] Correct UV coordinates for UpscaleQuadMesh
[x] Create a Shader.cpp and Shader.h file and move CreateShader() and LoadAllShaders() function to that
[x] write main.cpp file as main entry point
[x] Create the logger with assert
[x] Create a Arena Allocation system
    - NOTE: watch handmade hero and also check randy's resources
[x] Handle sRGB and Linear color format by 
	Loading textures with `DXGI_FORMAT_R8G8B8A8_UNORM_SRGB` and the GPU will do the sRGB -> Linear
	conversion itself.
	Then Paint on internal render texture as `DXGI_FORMAT_R8G8B8A8_UNORM` for correct calculations.
	Finally render the texture on the BackBuffer RenderTarget with `DXGI_FORMAT_R8G8B8A8_UNORM_SRGB`
	format so GPU does the Linear -> sRGB conversion.

# Inspiration
	Dungeon environment inspired by anime *Delicious in Dungeon*
	Adventures guild/quests inspired by anime *Overlord*
	Combat inspirted by game *Hyperlight Drifter*
	Skill tree inspired by a combination of games *Avencast + PathOfExile*
	Dungeon corruption spread highly inspired by game *Terraria*

# Gameplay loop:
	*NOT LORE HEAVY, just slight lore about each continent boss in inscriptions like Hyperlight drifter*
	Procedurally generated world, villages and dungeon, *3 Continents Human, Elf, Demon*
	Player can choose to play either of the character.
	First spawn at the starter town, near the edge of a forest with rags + rusty sword.
	Get quests from adventurers guild,
	Kill monsters in dungeon -> monster drops items -> Sell items
	-> Get better gear *More Power* -> Complete difficult quest *Higher rank quest unlocks*
	-> Player level go++ *Each level give stats to spend on skill tree*
	-> Unlock skill get strong -> Harder quests difficult enemies
	-> Enventually defeat the human continents dungeon boss
	-> Unlock travel to Elf then Demon contienet clear the continents
	-> Colonize *Monsters don't respawn every time you clear an area/continent that place is your to keep*
	
	*Game's END GOAL* Kill the final boss of each dungeon free continent from the demon taking over.
	*Dungeons spread like corruption in terraria*
	You clear the dungeon the dungeon corruption goes away, demons stop spawning.

# First Play (5-10 Minutes of FUN):
	Spawn in the forest
	Player goes to the village to explore *main building Adventurers Guild used to get dungeon quests*
	Register as adventurer
	Go to dungeon kill enemies, find treasure and useful items not just useless bullshit
	Items drops based on the area difficulty
	*Higher area difficulty = Better reward/ rare treasure & items drops*
	Each dungeon has a type like a pokemon lighting/grass/blood/fire, etc...
	Clear level and the final level for each dungeon has a boss based on dungeon type.
	Dungeon clear = defeat final boss/ dungeon stop spreading/corrupting world, monster spawn stops.
	
	*Player Goals*
	- Clear all dungeons
	- Get stronger
	- Get better gear
	- Final endgame Travel to Demon Continent and defeat Demon queen *or spare her for a secret ending*




# Game Starting Story:
- Hire a Voice actor with heavy voice like the one in Witcher 3, he'll tell the starting of the
Story Nothing too long just a few voice lines kinda like "Getting Over it" does it, commentory it is.
(Try with AI generated voice first)

## Chapter 1:
	Truck-kun? The mc gets isekaied?
	The scene starts in a modern 2026 city, the mc is a normal salary man, the voice line is:
	a salary man is walking on the sidewalk "Narrator: This is an average salary man..."
	
	The player gets the control of character "show on screen: press W to move", player moves the
	character, "Narrator: the average salaryman walks to work every morning doing the same work,
	again and again and again, just to survive"
	
	Player walk a few more steps and reachs a road corssing, which is green. *player has no control*
	salary man starts corssing the road and you hear a horn, the voice line:
	"Narrator: hmm... is that a horn? t-truck kun?" show an pixel art image i draw of salary man,
	surprised while a truck is rapidly approaching him on a collision course *BAM a crash sound effect*
	
	The salary man is lying on the ground "Narrator: looks like it was an unlucky day for this man"
	a crowd gathers around him, some starts to take pictures and some starts to make snaps, flashes
	of phones *this should be a in game, npc's doing this, no drawn pixel art*
	
	"Narrator: the salaryman seems to be bleeding out, whilest the crowd stands around him, talking
	pictures and making snaps, forgetting to call the ambulance"
	the main playable characters comes out to call for ambulance
	*show this but super subtle, don't focus on the guy calling for ambulance*
	as the screen fades to black "Narrator: looks like someone is finally calling for some help, but
	its might be too late" *a faint purple magic circle appears around the salaryman and the person*
	*calling an ambulance gets caught in it too as the screen screen fades to black, npc's chat boxes*
	*shows surprise like "oh!" "what?" "what's that?"
	
	**THE MAIN FOCUS SHOULD BE THE SALARYMAN, the rest of the npc's crowd should be black silloute**
	**of people, even the mc who's calling the ambulance should be a black silloute, just a bit towards**
	**the salaryman, who will be isekaid as the hero, just close enough to get caught in the**
	**teleportation circle**

## Chapter 2:
	We continue as the hero, presented in front of a goddess, golden and white clothing as tall as
	a small bus, radiating golden particle effects.	
	"Narrator: ah the typical trope... the salaryman seems to have been isekaied it seems presented
	in front of a god"
	
	From here on the converstion is between the salaryman and the goddess with chatboxes on there
	heads.
	The god tells the salaryman that he died, but she's giving him a second chance if he does what
	she's asking. Her world is under attack, the demon continent is taking over the world, that
	she'll provide him with cheat skill potential to level up to such hights and rival any demon,
	he'll grow as strong as a demon king and defeat him and then if he wishes he can return to his
	world.
	The player gets one option to reply "I Accept"
	
	"Narrator: the goddess offers him a chance to return to his world and have a second chance at life
	if he defeats the demon king and claims the title of the hero. On the verge of death, left with
	no choice he accepts"

	The goddess teleports the hero and the screen fades to golden white glow and the player is
	finds themself in the forest, a very dangerous one at that and the player is not the salaryman
	he's a the person who was making the phone call to ambulance.

	"Narrator: But you, are not him, you are just a normal person living comfortable, you are the
	person who was calling the ambulance dragged into this mess. The other world doesn't treat
	accidental visits kindly, especially during war. Your sole goal is to survive and find a way home.
	Defeating the demon king seems like the only option or finding the hero.... This.. is your journey"
	
	The players gets full control the narrator goes quiet.
	The world map is like a circle, with the starter village where hero spawns at the center and the
	and human continent is a small circle in the center of the world, surrounded by the demon
	continent, only thing seperating them is the water?.
	
	**Dungeons breaks are the only way the demons make there way to the human continents**
	**Adventurues guild is the sole organization holding them at bay, but they are low on people**
	
	*water is used to lock progression as player will find a boat eventually which will let him sail*
	*to the demon continent*
	
	- The player spawn right at the edge, near the village that is half destroyed,
	*This will be known to the player later that the hero was sent to the safest village/the main city
	*in the center of the town*