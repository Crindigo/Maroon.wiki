Thinking of changing modifiers to a filter chain model, where you define a list of modifiers in the admin and they are executed in order, applying each of their effects to a default action, possibly with a way to break out of the chain. Equipment prefixes/affixes could just append a new filter - "Flaming" adds an AddElement(Fire), and "of Poison" adds an AddStatus(Poison).

Armor may also want to work this way, instead of having a massive form listing status defenses, element defenses, etc. just have modifiers on each character's equipment filter the action to reduce damage. In both cases, perhaps have an "execute default modifier" option on attack/defense equipment which if checked will automatically set the damage/reduce damage.

```php
<?php

namespace Maroon\RPGBundle\Modifiers\WeaponEffects;
use Maroon\RPGBundle\Battle\Actions\WeaponAttack;

/**
 * just have a getName() maybe?
 * @RPG\WeaponEffect(name="Higher HP, Higher Damage")
 */
class HigherHpHigherDamage extends BaseWeaponEffect {
  public function getConfiguration() {
    return array(
      'maxFactor' => array('float', 'default' => 2, 'range' => '1-4'),
    );
  }

  public function apply(WeaponAttack $action) {
    $source = $action->getSource();
    $mult = $source->getHP() / $source->getMaxHP();
    //$damage = $source->getAttack() * 2 / $target->getDefense();
    $damage = $action->getDefaultWeaponDamage();
    $damage = $damage * (1 + ($this->config['maxFactor'] - 1) * $multiplier);
    $action->setDamage($damage);
    $action->ignoreDefense();
  }
}
```

```php
<?php

namespace Maroon\RPGBundle\Modifiers\ArmorEffects;
use Maroon\RPGBundle\Battle\Actions\Action;

class AdjustElementalDamage extends BaseArmorEffect {
  public function getConfiguration() {
    return array(
      'elements' => 'object',
    );
  }

  public function validateConfiguration($config) {
    // make sure $config['elements'] is valid
  }

  public function apply(Action $action) {
    $damage = $action->getDamage();
    foreach ( $this->config['elements'] as $element => $factor ) {
      $mult = $factor / 100;
      $adjust = $mult * $action->getElementalDamage($element); // attacks can be like 50% fire, 50% ice, etc.
      $damage += $adjust;
    }
    $action->setDamage($damage);
  }
}
```

Possibly (for now, laziness reasons) configure modifiers with Yaml?

```
WeaponEffects_HigherHpHigherDamage:
  maxFactor: 3

WeaponEffects_AddStatusEffect:
  effectName: Poison

WeaponEffects_AddElement:
  elementName: Fire

# ---

ArmorEffects_AdjustElementalDamage:
  elements: {Fire: -50, Ice: -25}

```

```php
<?php

$action->getSource();
$action->getTargetType();
$action->getTarget();
$action->getTargetPosition();
$area = $action->getTargetArea();

$area->getType();
$area->getRadius();
$positions = $area->getPositions();
foreach ( $positions as $pos ) {
  echo $pos->getX(), ' ', $pos->getY();
}
```