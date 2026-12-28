
from ursina import *
from ursina.prefabs.first_person_controller import FirstPersonController
import random
import threading
import time as pytime

app = Ursina()

window.title = "TRIBAL SURVIVAL 3D"
window.borderless = False
window.fullscreen = False
window.exit_button.visible = False
window.fps_counter.enabled = True

# ---------------- SETTINGS ----------------

health = 100
wood = 0
stone = 0
ammo = 30

selected = "AWM"
game_started = False
mouse_captured = False

resources = []
enemies = []
pickups = []
enemy_bases = []

last_attack = 0
last_shot = 0
last_build = 0

# ---------------- SOUND ----------------

def beep(freq=400, duration=100):
    try:
        import winsound
        threading.Thread(
            target=lambda: winsound.Beep(freq, duration),
            daemon=True
        ).start()
    except:
        pass

# ---------------- ENVIRONMENT ----------------

Sky()
scene.fog_density = .015
scene.fog_color = color.rgb(155, 195, 205)

sun = DirectionalLight()
sun.look_at(Vec3(1, -2, -1))
AmbientLight(color=color.rgba(130, 130, 130, 255))

ground = Entity(
    model="plane",
    scale=150,
    texture="white_cube",
    texture_scale=(80, 80),
    color=color.rgb(83, 125, 65),
    collider="box"
)

# ---------------- MENU ----------------

intro = Entity(parent=camera.ui)

title = Text(
    "TRIBAL SURVIVAL",
    parent=intro,
    origin=(0, 0),
    y=.28,
    scale=3,
    color=color.rgb(190, 230, 110)
)

subtitle = Text(
    "EXPLORE  •  COLLECT  •  CRAFT  •  SURVIVE",
    parent=intro,
    y=.12,
    origin=(0, 0),
    scale=1.1
)

play_button = Button(
    text="PLAY NOW",
    parent=intro,
    scale=(.25, .075),
    y=-.12,
    color=color.rgb(170, 210, 80)
)

lobby = Entity(parent=camera.ui, enabled=False)

Text(
    "SURVIVOR LOBBY",
    parent=lobby,
    y=.38,
    origin=(0, 0),
    scale=2,
    color=color.rgb(190, 230, 110)
)

Text(
    "YOUR CHARACTER",
    parent=lobby,
    x=-.45,
    y=.18,
    origin=(0, 0),
    scale=1.1
)

Text(
    "SERVERS",
    parent=lobby,
    x=.35,
    y=.18,
    origin=(0, 0),
    scale=1.1
)

preview = Entity(
    parent=lobby,
    model="cube",
    color=color.rgb(90, 145, 95),
    scale=(.55, 1.2, .35),
    position=(-.45, -.12, 0)
)

server_text = Text(
    "ASIA - SURVIVAL 01\n\nASIA - SURVIVAL 02\n\nEUROPE - SURVIVAL 01",
    parent=lobby,
    x=.20,
    y=.02,
    scale=1
)

start_button = Button(
    text="START GAME",
    parent=lobby,
    scale=(.25, .075),
    y=-.30,
    color=color.rgb(170, 210, 80)
)

# ---------------- PLAYER ----------------

player = FirstPersonController(
    position=(0, 2, 0),
    speed=7,
    jump_height=2,
    gravity=1
)

player.cursor.visible = False
player.enabled = False

# ---------------- HUD ----------------

hud = Entity(parent=camera.ui, enabled=False)

stats = Text(
    parent=hud,
    text="",
    position=(-.86, .43),
    scale=1.15,
    background=True
)

notice = Text(
    parent=hud,
    text="",
    origin=(0, 0),
    y=.25,
    scale=2,
    color=color.yellow
)

crosshair = Text(
    parent=hud,
    text="+",
    origin=(0, 0),
    scale=1.5
)

hotbar = Text(
    parent=hud,
    text="[1] GUN     [2] STONE     [3] HATCHET",
    origin=(0, 0),
    y=-.45,
    scale=1.1,
    background=True
)

controls = Text(
    parent=hud,
    text="WASD Move | Click Shoot/Farm | E Collect | R Reload | ENTER Unlock",
    position=(-.86, -.47),
    scale=.75
)

def message(text):
    notice.text = text
    invoke(setattr, notice, "text", "", delay=1.3)

def update_hud():
    stats.text = (
        f"HEALTH: {health}\n"
        f"WOOD: {wood}\n"
        f"STONE: {stone}\n"
        f"AMMO: {ammo}\n"
        f"WEAPON: {selected}"
    )

# ---------------- WEAPON MODELS ----------------

weapon_holder = Entity(parent=camera, position=(.55, -.45, 1))

def clear_weapon():
    for child in list(weapon_holder.children):
        destroy(child)

def weapon_model(name):
    clear_weapon()

    if name == "AWM":
        # Long sniper-style model
        Entity(
            parent=weapon_holder,
            model="cube",
            scale=(.12, .13, .95),
            position=(0, 0, 0),
            color=color.dark_gray
        )
        Entity(
            parent=weapon_holder,
            model="cube",
            scale=(.19, .16, .32),
            position=(0, -.08, .35),
            color=color.brown
        )
        Entity(
            parent=weapon_holder,
            model="cylinder",
            scale=(.09, .09, .23),
            rotation=(90, 0, 0),
            position=(0, .12, -.1),
            color=color.black
        )

    elif name == "Musket":
        Entity(
            parent=weapon_holder,
            model="cube",
            scale=(.13, .13, .75),
            color=color.rgb(100, 65, 35)
        )
        Entity(
            parent=weapon_holder,
            model="cube",
            scale=(.10, .10, .38),
            position=(0, 0, -.28),
            color=color.dark_gray
        )

    elif name == "Pistol":
        Entity(
            parent=weapon_holder,
            model="cube",
            scale=(.22, .14, .35),
            color=color.dark_gray
        )
        Entity(
            parent=weapon_holder,
            model="cube",
            scale=(.13, .28, .13),
            position=(0, -.18, .08),
            color=color.brown
        )

    elif name == "STONE":
        Entity(
            parent=weapon_holder,
            model="sphere",
            scale=.30,
            color=color.gray
        )

    elif name == "HATCHET":
        Entity(
            parent=weapon_holder,
            model="cube",
            scale=(.07, .65, .07),
            color=color.brown
        )
        Entity(
            parent=weapon_holder,
            model="cube",
            scale=(.4, .18, .12),
            position=(.15, .23, 0),
            color=color.gray
        )

def select_weapon(name):
    global selected
    selected = name
    weapon_model(name)
    message(name + " SELECTED")
    update_hud()

# ---------------- RESOURCES ----------------

def make_tree(x, z):
    tree = Entity(
        model="cylinder",
        position=(x, 1.2, z),
        scale=(.6, 2.4, .6),
        color=color.rgb(105, 65, 35),
        collider="box"
    )

    Entity(
        parent=tree,
        model="sphere",
        position=(0, 1.1, 0),
        scale=2.4,
        color=color.rgb(35, 105, 45)
    )

    tree.resource_type = "wood"
    tree.resource_hp = 3
    resources.append(tree)

def make_rock(x, z):
    rock = Entity(
        model="sphere",
        position=(x, .6, z),
        scale=(1.2, .9, 1.1),
        color=color.rgb(115, 115, 120),
        collider="sphere"
    )

    rock.resource_type = "stone"
    rock.resource_hp = 3
    resources.append(rock)

for i in range(100):
    x = random.uniform(-65, 65)
    z = random.uniform(-65, 65)

    if abs(x) < 9 and abs(z) < 9:
        continue

    if random.random() < .65:
        make_tree(x, z)
    else:
        make_rock(x, z)

# ---------------- BUILDINGS ----------------

def make_building(x, z):
    base = Entity(
        model="cube",
        position=(x, 1.5, z),
        scale=(7, 3, .3),
        color=color.rgb(110, 75, 45),
        collider="box"
    )

    Entity(
        model="cube",
        position=(x, 1.5, z + 3.5),
        scale=(7, 3, .3),
        color=color.rgb(110, 75, 45),
        collider="box"
    )

    Entity(
        model="cube",
        position=(x - 3.5, 1.5, z),
        scale=(.3, 3, 7),
        color=color.rgb(110, 75, 45),
        collider="box"
    )

    Entity(
        model="cube",
        position=(x + 3.5, 1.5, z),
        scale=(.3, 3, 7),
        color=color.rgb(110, 75, 45),
        collider="box"
    )

    Entity(
        model="cone",
        position=(x, 4, z),
        scale=(5, 2, 5),
        color=color.rgb(70, 55, 40)
    )

    # Different weapons inside the building
    make_pickup(x - 1, z, "Pistol")
    make_pickup(x, z, "Musket")
    make_pickup(x + 1, z, "AWM")

def make_pickup(x, z, name):
    p = Entity(
        model="cube",
        position=(x, .5, z),
        scale=(.2, .15, .8),
        color=color.gold if name == "AWM" else color.brown,
        collider="box"
    )
    p.pickup_type = name
    pickups.append(p)

make_building(15, -15)
make_building(-20, -20)
make_building(25, 20)

# ---------------- ENEMY BASES ----------------

def make_enemy_base(x, z):
    Entity(
        model="cube",
        position=(x, 1, z),
        scale=(6, 2, .3),
        color=color.rgb(105, 55, 45),
        collider="box"
    )

    Entity(
        model="cube",
        position=(x, 1, z + 3),
        scale=(6, 2, .3),
        color=color.rgb(105, 55, 45),
        collider="box"
    )

    Entity(
        model="cube",
        position=(x - 3, 1, z),
        scale=(.3, 2, 6),
        color=color.rgb(105, 55, 45),
        collider="box"
    )

    Entity(
        model="cube",
        position=(x + 3, 1, z),
        scale=(.3, 2, 6),
        color=color.rgb(105, 55, 45),
        collider="box"
    )

    enemy_bases.append((x, z))

# ---------------- ENEMIES ----------------

def make_enemy(x, z):
    enemy = Entity(
        model="cube",
        position=(x, 1, z),
        scale=(.8, 1.8, .6),
        color=color.rgb(160, 65, 50),
        collider="box"
    )

    Entity(
        parent=enemy,
        model="sphere",
        position=(0, .65, 0),
        scale=.65,
        color=color.rgb(190, 145, 105)
    )

    enemy.hp = 100
    enemy.attack_timer = random.uniform(1, 4)
    enemy.build_timer = random.uniform(20, 35)
    enemies.append(enemy)

for i in range(8):
    make_enemy(
        random.uniform(-35, 35),
        random.uniform(-35, 35)
    )

# ---------------- MOUSE AND GAME START ----------------

def begin_game():
    global game_started, mouse_captured

    game_started = True
    intro.enabled = False
    lobby.enabled = False
    hud.enabled = True
    player.enabled = True

    mouse.locked = True
    mouse.visible = False
    mouse_captured = True

    select_weapon("AWM")
    update_hud()
    beep(600, 150)

play_button.on_click = lambda: show_lobby()
start_button.on_click = begin_game

def show_lobby():
    intro.enabled = False
    lobby.enabled = True
    beep(500, 120)

# ---------------- FARMING ----------------

def farm():
    global wood, stone

    hit = raycast(
        camera.world_position,
        camera.forward,
        distance=5,
        ignore=[player]
    )

    if not hit.hit:
        message("NOTHING IN FRONT")
        return

    target = hit.entity

    if selected == "HATCHET":
        if getattr(target, "resource_type", None) != "wood":
            message("HATCHET FARM ONLY WOOD")
            beep(180, 100)
            return

        wood += 5
        target.resource_hp -= 1
        message("WOOD +5")
        beep(350, 100)

    elif selected == "STONE":
        if getattr(target, "resource_type", None) != "stone":
            message("STONE TOOL ONLY STONE")
            return

        stone += 3
        target.resource_hp -= 1
        message("STONE +3")
        beep(250, 120)

    else:
        message("SELECT STONE OR HATCHET")
        return

    if target.resource_hp <= 0:
        resources.remove(target)
        destroy(target)

    update_hud()

# ---------------- SHOOTING ----------------

def shoot():
    global ammo, last_shot

    if pytime.time() - last_shot < .35:
        return

    last_shot = pytime.time()

    if ammo <= 0:
        message("PRESS R TO RELOAD")
        return

    ammo -= 1

    beep(100, 100)

    hit = raycast(
        camera.world_position,
        camera.forward,
        distance=70,
        ignore=[player]
    )

    if hit.hit and hit.entity in enemies:
        enemy = hit.entity

        damage = 100
        if selected == "Musket":
            damage = 45
        elif selected == "Pistol":
            damage = 30

        enemy.hp -= damage
        message("HIT! -" + str(damage))

        if enemy.hp <= 0:
            enemies.remove(enemy)
            destroy(enemy)
            message("ENEMY DEFEATED")

    update_hud()

# ---------------- PICKUP ----------------

def collect():
    for p in pickups[:]:
        if distance(player.position, p.position) < 3:
            select_weapon(p.pickup_type)
            pickups.remove(p)
            destroy(p)
            beep(650, 100)
            message(p.pickup_type + " COLLECTED")
            return

    message("NOTHING NEARBY")

# ---------------- CRAFTING ----------------

def craft_wall():
    global wood, stone

    if wood >= 10 and stone >= 5:
        wood -= 10
        stone -= 5

        wall = Entity(
            model="cube",
            position=player.position + player.forward * 4,
            scale=(4, 3, .3),
            color=color.rgb(110, 80, 50),
            collider="box"
        )

        message("WALL CRAFTED!")
        beep(500, 150)
        update_hud()
    else:
        message("NEED 10 WOOD + 5 STONE")

# ---------------- INPUT ----------------

def input(key):
    global mouse_captured, ammo

    if key == "enter" and game_started:
        mouse_captured = not mouse_captured
        mouse.locked = mouse_captured
        mouse.visible = not mouse_captured

    if not game_started:
        return

    if key == "left mouse down":
        if not mouse_captured:
            mouse_captured = True
            mouse.locked = True
            mouse.visible = False
            return

        if selected in ("STONE", "HATCHET"):
            farm()
        else:
            shoot()

    if key == "1":
        select_weapon("AWM")

    if key == "2":
        select_weapon("STONE")

    if key == "3":
        select_weapon("HATCHET")

    if key == "4":
        select_weapon("Musket")

    if key == "5":
        select_weapon("Pistol")

    if key == "e":
        collect()

    if key == "r":
        ammo = 30
        beep(300, 180)
        message("RELOADED")
        update_hud()

    if key == "c":
        craft_wall()

# ---------------- ENEMY AI ----------------

def update():
    global health, last_attack, last_build

    if not game_started:
        return

    if not mouse_captured:
        return

    for enemy in enemies[:]:
        d = distance(enemy.position, player.position)

        # Enemies follow the player
        if 3 < d < 35:
            enemy.look_at(player.position)
            enemy.position += enemy.forward * time.dt * 1.5

        # Enemies occasionally attack
        enemy.attack_timer -= time.dt

        if d < 3 and enemy.attack_timer <= 0:
            health -= 5
            enemy.attack_timer = 4
            message("ENEMY ATTACK!")
            beep(120, 150)

            if health <= 0:
                health = 100
                player.position = Vec3(0, 2, 0)
                message("RESPAWNED")

            update_hud()

        # Enemy base construction
        enemy.build_timer -= time.dt

        if enemy.build_timer <= 0:
            enemy.build_timer = random.uniform(25, 40)

            if random.random() < .3:
                make_enemy_base(
                    enemy.x + random.uniform(-5, 5),
                    enemy.z + random.uniform(-5, 5)
                )
                message("ENEMY BASE BUILT!")

# ---------------- START ----------------

weapon_model("AWM")
update_hud()
app.run()
