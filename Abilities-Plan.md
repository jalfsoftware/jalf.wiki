- abilities
    - AbstractAbility
        - ctor(Player player)
    - AbstractActivatetableAbility(player)
        - keycode
    - GodModeAbility : AbstractAbility
        - player.setGodMode(true)
    - FireBallAbility : AbstractAbility
        - keycode = keys.X
        - fireFireball(){
          FireballEntity = new FireballEntity(player.getX(), playergetY, direction)
        }
        - player.gamescreen.addEntity

- entities
    - Player
        - feld: godMode =false
        - setGodMode
        - getGodMode

        takeDamage überschreiben

