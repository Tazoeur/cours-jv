---
marp: true
theme: rose-pine
class:
    - dawn
footer: Guillaume Latour - Condorcet - 2025
paginate: true
math: mathjax
---
<style scoped>
p {
    font-size: 20px;
}
</style>
<style>
  .container {
    display: flex;
  }
  .col {
    flex: 1;
  }
</style>
<!-- header: Snake -->
<!-- _header: '' -->
<!-- _paginate: false -->
<!-- _class: moon -->
# :snake: Snake

---

* Créer la scène "Main" avec un `Node` de base
* Attacher un script avec le code suivant

```gdscript
var score: int
var game_started: bool = false

var cells: int = 20
var cell_size: int = 50
```

* ajouter un `Sprite2D` "Background" et y lier l'image de background présente dans le dossier asset
* faire un offset x: 500px, y: 550px
* Aller dans Project Settings > Display > Windows pour changer le format de la fenetre en 1000 par 1050

* Créer une nouvelle scène pour un peu le "HUD" (`CanvasLayer`) avec les enfants suivants:
  * `Panel`: "ScorePanel"
  * `Label`: "ScoreLabel"
* font size: 40
* changer la police

* Créer une nouvelle scène "SnakeSegment" de type `Panel`
* size: 50x50, change color
* save

* Ajouter la scène HUD dans le Main
* rajouter la scène du SnakeSegment comme attribut de la scène Main avec `@export var snake_scene: PackedScene`
* rajouter les variables suivantes dans le script Main

```gdscript
var old_data: Array
var snake_data: Array
var snake: Array
var start_position = Vector2(9,9)
var up = Vector2(0,-1)
var down = Vector2(0,1)
var left = Vector2(-1,0)
var right = Vector2(1,0)

var move_direction: Vector2
var can_move: bool
```

* implémenter la fonction `new_game`

```gdscript
func new_game():
  score = 0
  $HUD.get_node("ScoreLabel").text = "SCORE: " + str(score)
  move_direction = up
  can_move = true
  generate_snake()

```

* implémenter la fonction `generate_snake`

```gdscript
func generate_snake():
  old_data.clear()
  snake_data.clear()
  snake.clear()
  for i in range(3):
    add_segment(start_pos + Vector2(0,i))
```

* implémenter la fonction `add_segment`

```gdscript
func add_segment(pos)
  snake_data.append(pos)
  var snake_segment = snake_scene.instanciate()
  snake_segment.position = (pos * cell_size) + Vector2(0,cell_size)
  add_child(snake_segment)
  snake.append(snake_segment)
```

* créer un `Timer` "MoveTimer" qui va controler le temps entre deux mouvements du serpent
* rajouter les actions "move_up", "move_down", "move_right", "move_left" dans Project Settings > Input Map > Add

* implémenter la fonction `move_snake`

```gdscript
func _process(delta):
  move_snake()

func move_snake():
  if not can_move:
    return

  if Input.is_action_just_pressed("move_down") and move_direction != up:
    move_direction = down
    can_move = false
    if not game_started:
      start_game()
  elif ...
```

* lier l'event `timeout` du "MoveTimer" au script de "Main"

```gdscript
func _on_move_timer_timeout():
  can_move = true
  old_data = [] + snake_data
  snake_data[0] += move_direction
    snake_data[0]
  for i in range(len(snake_data)):
    if i > 0:
      snake_data[i] = old_data[i-1]
    snake[i].position = (snake_data[i] * cell_size) + Vector(0, cell_size)
  check_out_of_bounds()
  check_self_eaten()
  check_food_eaten()
```

* implémenter les fonctions de check

```gdscript
func check_out_of_bounds():
 if snake_data[0].x < 0 or snake_data[0].x > cells - 1 or snake_data[0].y < 0 or snake_data[0].y > cells - 1:
  end_game()
  
func check_self_eaten():
 for i in range(1, len(snake_data)):
  if snake_data[0] == snake_data[i]:
   end_game()
   
func check_food_eaten():
 #if snake eats the food, add a segment and move the food
 if snake_data[0] == food_position:
  score += 1
  $Hud.get_node("ScoreLabel").text = "SCORE: " + str(score)
  add_segment(old_data[-1])
  move_food()

```

* créer un child node "Food" `Sprite2D` et lui donner l'asset de la pomme
* définir un offset de 25x25px pour que la pomme soit au centre

* implémenter le spawn d'un fruit

```gdscript
func move_food():
 while regen_food:
  regen_food = false
  food_position = Vector2(randi_range(0, cells - 1), randi_range(0, cells - 1))
  for i in snake_data:
   if food_position == i:
    regen_food = true
 $Food.position = (food_position * cell_size)+ Vector2(0, cell_size)
 regen_food = true
```

* Créer la scène "GameOverMenu" `CanvasLayer`
* Ajouter les noeuds suivants et leur donner du texte et une apparence satisfaisante
  * `Panel` "GameOverPanel"
  * `Label` "ResultLabel"
  * `Button` "RestartButton"

* Rajouter un signal "restart" dans le script de "GameOverMenu" avec `signal restart`
* Lier l'event "RestartButton" pressed au signal "restart" avec `restart.emit()`
* Rajouter la scène "GameOverMenu" à la scène principale
* la cacher dans la fonction `new_game` avec `$GameOverMenu.hide()`
* rajouter la gestion de la pause dans `new_game` avec `get_tree().paused = false`

* implémenter le game over

```gdscript
func end_game():
 $GameOverMenu.show()
 $MoveTimer.stop()
 game_started = false
 get_tree().paused = true
```

* lier l'event `restart` au script de "Main" pour lancer la fonction `new_game()`
* rajouter un groupement dans la scène de "SnakeSegment" (Node > Groups > new > "segments")
* dans `new_game`, rajouter la logique pour tout supprimer: `get_tree().call_group("segments", "queue_free")`

