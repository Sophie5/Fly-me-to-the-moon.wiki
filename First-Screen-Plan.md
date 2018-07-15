## Notes
##### Abstraction:
  High level -> Medium level -> Low level

#####  High level:
    Run the controller that controls what characters are in the level
    Trigger an event

#####  Medium level:
    Run event

#####  Low level:
    How the event happens

##### Preload Functions:
  Stuff we want to happen before the game/level/screen 
  * Download assets and configurations from the server

##### Create Functions:
  Stuff we want on the current screen
  * Create the objects that will be on the screen using the assets we loaded

##### Update Functions:
  Things we want to change during gameplay
  *  Manage change

## Next Steps:
  Finish Phaser Tutorial

  Build a single room with the player character and one interactable object

  ##### Design:
    - What functionality do we want out of this?
    - Load art assets from a server
    - Create the correct objects in the level
    - Move the player around when they click on the ground
    - Let them interact with an object

  ##### Implementation:
  Pseudocode for what could be needed for the first screen:

    # Top Level

    config = read('levelConfig.json')

    def preload():
        load_assets(config)

    def create():
        init_scene(config)
        objects = init_objects(config)
        player = init_player(config)
        menu = init_gui(config)

    def update():
        if left_click:
            player.move(click.pos)
        elif right_click:
            menu.open(click.pos)

    # First layer of abstraction

    def init_scene(config):
        # Makes background canvas and loads static art objects

    def init_objects(config):
        # Loads interactable objects
        objects = list()
        for object in config.get('levelObjects', list()):
            objects.append(ObjectClass(object))
        return objects

    def init_player(config):
        # Loads player character
        return PlayerClass(config)

    def init_gui(config):
        # Loads gui objects like the context menu
        return ContextMenu(config)

    # Mid layer of abstraction

    class ObjectClass:
        def __init__(object):
            # Loads the art and the position
            # Populates object_data

        def on_click(self):
            # Returns values to the context menu when this object is clicked on
            return object_data

    class PlayerClass:
        inventory = list()

        def __init__(config):
            # Loads the art and the position
            # Populates inventory

        def move(self, position):
            # Moves to position

    class ContextMenu:

        def __init__(config):
            # Loads art

        def open(self, position):
            # Opens context menu at position
            # Activates contextual objects
