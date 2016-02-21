In order to give the game engine a powerful way on providing graphics, the Simple and Fast Multimedia Library or SFML shall be used. Some of the classes will be inherited from a class in SFML to utilize its given features. Though, due to the component based architecture of the engine, some of its classes can stand alone.  

**A. GameObject **

Allows the creation of an object and storage of information about it. The engine allows game objects to add and remove components. Vector2f and Vector3f from SFML were also used to control the positions and movement of the game object.  
Methods: 
 void SetPosition(sf::Vector2f position);  void SetScale(sf::Vector2f scale);  void SetRotation(sf::Vector3f rotation);  void SetTag(int tag);  void SetName(string name);  void Translate(sf::Vector2f direction);  void Rotate(sf::Vector3f rotation);  void Scale(sf::Vector2f scale);  void AddComponent(Component* component);  void RemoveComponent(int componentID);  void ViewObjectComponents();  

**B. Component **

An abstract class that allows the creation of components that can be attached to the GameObject. This class shall be inherited by other classes like Animator, SpriteRenderer, and PlayerMovement so that it would be possible to attach it to specific game objects. 
Methods: 
 Int GetComponentID();  string& GetComponentName();  

**C. SpriteRenderer **

Allows the creation of Sprites by using SFML’s sf::Texture and sf::Sprite. The texture of a sprite can be immediately be set to the specific sprite by using a specific method. The Animator component was used to allow animations if ever desired to be used. 
Methods: 
 void SetSprite(string filename); 
 
**D. Animation **

Allows the collection of different Textures to be animated. A vector of sf::Texture was used to store all the required texture for a specific animation.  
Methods: 
 void AddTexture(sf::Texture texture);  void GetFrame(int index);  int GetFramesCount();  

**E. Animator **

Allows the playing of a set of animation. This component requires Animations which will be played on specific events. 
Methods: 
 void SetAnimation(const Animation& animation);  void SetFrameTime(sf::Time time);  void Play();  void SetLooped(bool looped);  const Animation* GetAnimation();  bool IsPlaying(); 
 
**F. Collision **

Allows the checking of collision between two Sprites. DISCLAIMER: The original author of this class is Nick Koirala (original version) and ahnonay (SFML2 compatibility).  
Methods: 
 bool PixelPerfectTest(const sf::Sprite& Object1 ,const sf::Sprite& Object2, sf::Uint8 AlphaLimit = 0); 
 bool CreateTextureAndBitmask(sf::Texture &LoadInto, const std::string& Filename);  bool CircleTest(const sf::Sprite& Object1, const sf::Sprite& Object2);  bool BoundingBoxTest(const sf::Sprite& Object1, const sf::Sprite& Object2);  

**G. Layer **

Allows the separation of Sprites per layers. This shall fix issues regarding overlapping images. Each layer contains a vector of Sprites which will be rendered according to its index number. 
Methods: 
 void Render(sf::RenderWindow *window);  void AddSprite(sf::Sprite sprite);  

**H. SoundManager **

Allows the collection of different sounds effects and background music. These shall be contained inside a vector. A method to play the specified track was also included. 
Methods: 
 void AddSound(Sound music);  void PlayBGMusic(string name);  

**I. Sound **

Allows the creation of sounds that can be used using the SoundManager. 
Methods: 
 void InitializeSound(string name, SoundType sound, const string& filename);
  
**J. GUIObject **

Allows the creation of GUIs that can be used as buttons. This is an abstract class which is inherited by GUISelector, GUIImage, and GUILabel. 
Methods: 
 void setTag(unsigned int tag); 
 void getTag();  void addChild(GUIObject* obj);  void removeChild(GUIObject* obj);  void draw(sf::RenderTarget& target, sf::RenderStates states);  virtual onDraw (sf::RenderTarget& target, const sf::RenderStates states); 
   
**K. GUIDelegate **

An abstract class that allows the setting of different effects whenever a GUI/button is selected or pressed. 
Methods: 
 virtual void unSelect(GUIObject* p_object) = 0;  virtual void onSelect(GUIObject* p_object) = 0;  virtual void activate(GUIObject* p_object) = 0; 
 
**L. Scenes/Screens **

Allows control over which are supposed to be enabled. Scenes can be used to separate the features of a game, ie. Battle System, Terrain Navigation, and Party Creation. 
 Methods: 
 virtual void Start() = 0;  virtual void Load() = 0;  virtual void Update(float time) = 0;  virtual void Exit() = 0;  virtual void DrawScene(sf::Window& window) = 0;  void SetSceneName(const string& name);  const string& GetSceneName();
  
**M. Unit **

Allows the creation of an RPG unit. This contains all basic RPG character elements. 
Methods: 
 void InitializeUnit(const string& name, float health, float mana, float strength, float attack, float magic, float agility, float dexterity, float luck, int level);  virtual bool BasicAttack(Unit* target) = 0;  virtual bool Flee() = 0; 
 virtual void Print() = 0;   bool   IsAlive();  string getName();  float  getStat(STAT stat);  int    getLevel();  

**N. PlayerMovement **

Allows the control of a GameObject for TerrainNavigation. An object must be tagged as Player. 
Methods: 
 void SetPlayer(GameObject* object);  void Update();  

**O. Enemy **

Allows the use of Artificial Intelligence to control over the possible enemies. Enemies inherited from the Unit class. 
Methods: 
 Enemy(const string& name, float health, float mana, float strength, float attack, float magic, float agility, float dexterity, float luck, int level);  bool BasicAttack(Unit* target) override; 