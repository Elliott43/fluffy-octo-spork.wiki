
# Table Of Contents ^1

1. [[Spanish Study Arena#Table Of Contents 1 |Table Of Contents]]
2. [[Spanish Study Arena#^2 |Description]]
3. [[Spanish Study Arena#Classes 3 |Classes]]
4. [[Spanish Study Arena#Functions 4 |Functions]]
5. [[Spanish Study Arena#Version 0 - (was titled `Psudo Code`) 5 |Version - 0]]
	5a. [[Spanish Study Arena#Main Game loop 5a |Main Game Loop]]
	5b. [[Spanish Study Arena#Battle Class 5b |Battle Class]]
	5c. [[Spanish Study Arena#Character Class 5c |Character Class]]
		- 5c1. [[Spanish Study Arena#Player Class 5c1 |Player Class]]
		- 5c1a. [[#Quiz file format 5c1a |Quiz File Format]]
		- 5c2. [[Spanish Study Arena#Enemy Class 5c2 |Enemy Class]]
	5d. [[#lib.py 5d |lib.py]]
	5e. [[#Quiz Data 5e |Quiz Data]]
# Description ^2
This is the workspace for my Spanish study game. All of the organization, programming, and thinking will happen in here. 

At this point, I have two objectives. First and foremost, I want the game to functional. It really just has to work. Second, I want it to be easily modified. I want to be able to add items, different arenas, and so on. At first, though, we will only focus on the very basics. 

The player will enter an arena and be put up against an enemy. They will take turns attacking each other. The player will have to answer a Spanish quiz question correctly to even get the chance to roll for hit. They will continue to fight through the arena until they die. They will regain their health on level up

Later, the player will be able to buy things like potions and other items in the shop to recoup their health and generally become stronger. For now, we will focus on the basics though.


# Classes ^3
- [x] Character
- [x] Enemy
- [x] Battle

# Functions ^4
most of the functions will be held within `lib.py`. They are mostly for convenience.
- [x] load_data - loads data from json file
- [x] ans function -- allows for interface with the user
- [x] save_highscore
# Version 0 - (was titled `Psudo Code`) ^5
note that, while this was originally meant to be pseudo code, python is so simple that writing code feels like writing pseudo code. I am considering rewriting it in java, in which case this could be considered pseudo code in some sence, because I am translating it into java; but still, it doesn't really count as pseudo code.
## Main Game loop ^5a
```python
player = creat_character()
running = True
while player.is_alive():
	enemy = create_enemy(player.get_level())
	battle = Battle(player, enemy)
```

## Battle Class ^5b
Although it could be done with a function, we are using a battle function so that we can add different types of battles in later
```python
import random

class Battle:
	def __init__(self, player, enemy):
		self.player = player
		self.enemy  = enemy
	
	def run(self):
		fighters = [self.player, self.enemy]
		order = random.choice(1,-1)
		
		while self.fighting():
			fighters[order].attack(fighters[order*-1])
			order *= -1
	
		return self.get_winner()
	
	def fighting(self):
		return self.player.is_alive() and self.enemy.is_alive()
	
	def get_winner(self):
		assert not self.fighting(), "You shouldn't be checking for a winner while fighters alive"
		
		if self.player.is_alive():
			return self.player()
		
		elif self.enemy.is_alive():
			return self.enemy():
		
		else:
			raise NotImplementedError("Both players died. You should check how this happened")
		
	
```

## Character Class ^5c
player and enemy will inherit from this class
```python
import random
from math import floor

class Character:
	def __init__(self):
		self.max_hp
		self.hp = 10
		self.atk = 0
		self.defen = 1
		self.agil = 1
		self.precision = 1
		self.lvl = 0
		self.exp = 0

	def take_damage(self, dmg):
		self.hp -= (dmg * self.defen)

	def check_hit(self, roll):
		return roll >= floor(10 * self.agil)

	def is_alive(self):
		return self.hp > 0

	def attack(self, opponent):
		attack_roll = random.randint(1,20) + self.precision
		damage_roll = random.randint(1, 10) + self.atk
		
		if not opponent.check_hit(attack_roll):
			return
			
		opponent.take_damage(damage_roll)
		
		if not opponent.is_alive():
			self.exp_up(opponent.get_level)

		

	def exp_ip(self, opponent_level):
		# This formula means nothing -- will balance later
		self.exp += opponent_level^random.randint(2,3) + random.randint(2,6)*opponent_level + random.randint(1,5)
		self.level_up()

	def level_up(self):
		while self.exp >= (exp_requirement := self.level^10 - 5*self.level + 14):
			self.exp -= exp_requirement
			self.level += 1
			self.stat_level_up()

	def stat_level_up(self):
		scale_factor = (1 + floor(self.level * .2))
		
		self.max_hp += random.randint(8,12) * scale_factor
		self.hp = self.max_hp
		self.defen *= .99 + (.01 * random.randint(-1,2))
		self.agil *= .99 + (.01 * random.randint(-1,2))
		if random.randint(1,0) == 1: self.atk += 1 * scale_factor
		else: self.precision += 1 * scale_factor
```

### Player Class ^5c1
```python
import lib
import random

class Player(Character):
	def __init__(self, name):
		self.name = name
		super().__init__(self)

	def attack(self, opponent):
		attack_roll = (random.randint(1,20) + self.precision) * self.quiz()
		damage_roll = random.randint(1, 10) + self.atk
		
		if not opponent.check_hit(attack_roll):
			return
			
		opponent.take_damage(damage_roll)
		
		if not opponent.is_alive():
			self.exp_up(opponent.get_level)

	def quiz(self):
		quiz_data = lib.load_data("quiz.json")
		question_type = random.choice(quiz_data.keys())
		question = random.choice(quiz_data[question_type].keys)
		answer = quiz_data[question_type][question][0]
		if question_type == "typed answer":
			return lib.ans(question) == answer

		answers = list(quiz_data[question_type][question])
		random.shuffle(answers)
		return lib.ans(question, answers) == answer
		

	

	
```
#### Quiz file format ^5c1a
this is the format of the file: quiz.json
```json
{
	"multiple choice": {"": ["correct_answer", "other_options", "other_options","other_options (option count may vary)"]},
	"typed answer": {"question": "correct answer"}
}
```
### Enemy Class ^5c2
```python
class Enemy(Character):
	enemy_number = 0

	def __init__(self, starting_exp, level=0):
		self.name = "Enemy #" + str(self.enemy_number)
		self.enemy_number += 1
		super().__init__(self)

		if level > 0:
			# Transforms levels into xp
			starting_exp += sum((i^10 - 5*i + 14) for i in range(1, level))

		self.exp_up(starting_exp)
```

## lib.py ^5d
lib.py is just a library of convenience functions. usually I would just copy and paste it over, but I don't know where it is rn, so I will just rewrite the important stuff. It is mostly there to manage interface with the user and access saved data.
```python
import json

def load_data(filename):
	with open(filename, "r") as f:
		return json.load(f)

def save_data(filename, data):
	with open(filename, "w") as f:
		return json.save(data, f, indent=4)

def ans(msg, questions=[], get_int=False):
	assert not (get_int and questions)
	if msg:
		print(msg)

	if get_int:
		answer = ""
		while not is_instance(answer, int):
			try:
				answer = int(input("> "))
	
				if is_instance(get_int, tuple):
					if answer not in range(get_int[0], get_int[1]):
						raise ValueError
			except ValueError:
				print("Please enter a valid integer")

		return answer
		
	if questions:
		for i in range(len(questions)):
			print(f"\t{i+1}) {questions[i]}")

		answer = ans(get_int=(0, len(answers))

		return questions[answer]

	return input("> ")

	

	

def save_highscore(player_name, highscore):
	highscore_data = json.load("highscores.json")
	highscore_data.append((player_name, highscore))
	highscore_data.sort(key=lambda x:x[1])
	
	json.save("highscores.json", highscore_data)
	
```

## Quiz Data ^5e
I am going to stop here for right now, because I don't have this data compiled, so I will just leave the dummy options and go work on making questions. 
```json
{
	"multiple choice": {"Which one is the correct answer": ["correct answer", "other options", "adsf","other options (option count may vary)"]},
	"typed answer": {"question": "correct answer"}
}
```