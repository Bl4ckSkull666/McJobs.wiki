max_pay: -1
percent_cost: 95
show_pay: true

timers:
  time_interval: 60    # Seconds to hold the Blocks in log file
  rejoin_interval: 360 # How long must a player wait before he/she can rejoin a join after leave in 
  player_save: 15      # After how much changes in Player Job data the player data will be saved.
  show_interval: 5     # Minutes between the merit messages
  delete_cache: 180    #

max_jobs:              # Create different max learnable jobs per server group
  default: 4
  Members: 5
  Admins:  6

ranks:                 # Player earn the rank is the job level higher or equals the number.
  novice:         1
  apprentice:    10
  trained:       20
  professional:  50
  veteran:      100
  expert:       250
  master:       500
  grandmaster: 1000

database:             # Type of User data database.
  type: yaml          # can be yaml or mysql. default on not of both use yaml
  username: user      # used by mysql, user to connect to database
  password: password  # The password which belongs to the username
  name: sql           # Name of the database where all data will be safed in
  host: localhost     # The host name/address to connect to the database
  port: 3306          #The port on the database is bind to.

advanced:
  language: en        # Default language in use
  usePerms: false     # Use permissions for allowed worlds & jobs.
  multiWorld: false   
  payment_type: money
  payment_mod: vault
  log_mod: none
  pay_scale: 1
  xp_modifier: 10
  pay_spawners: false
  spawn_distance: 8
  nopitch: false
  prune: false
  version: 3800
  
materials:
  mob_spawner: SPAWNER
  diode_block_off: REPEATER
  redstone_torch_off: REDSTONE_TORCH
  rails: RAIL
  detector_rail: DETECTOR_RAIL 
  powered_rail: POWERED_RAIL 
  water: WATER 
  stationary_water: WATER 
  lava: LAVA 
  stationary_lava: LAVA