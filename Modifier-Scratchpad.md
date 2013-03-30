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

Possibly (for now, laziness reasons) configure modifiers with Yaml?

```
WeaponEffects.HigherHpHigherDamage:
  maxFactor: 3

WeaponEffects.AddStatusEffect:
  effectName: Poison

WeaponEffects.AddElement:
  elementName: Fire
```