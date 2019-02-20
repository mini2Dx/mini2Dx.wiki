The particle effects functionality is built on top of LibGDX's particle effects.

The Particle Editor
------------------------------

See [LibGDX's Particle Editor documentation](https://github.com/libgdx/libgdx/wiki/2D-Particle-Editor).

Using Particle Effects
------------------------------

**Loading the ParticleEffects**

You can load the particle effect using mini2Dx's [ParticleEffect class](http://javadoc.mini2dx.org/latest/org/mini2Dx/core/graphics/ParticleEffect.html).

```java
		ParticleEffect effect = new ParticleEffect();
		effect.load(Gdx.files.internal("explosion.p"), Gdx.files.internal("particles"));
		effect.setPosition(gc.getWidth() / 2f, gc.getHeight() / 2f);
		effect.start();
```

If your particle effect is used a lot in your game, it is good to load the effect into a [ParticleEffectPool](http://javadoc.mini2dx.org/latest/org/mini2Dx/core/graphics/ParticleEffectPool.html).

```java
ParticleEffectPool pool = new ParticleEffectPool(effect, 0, 70);
```

**Updating your Particle Effect**

```java
effect.update(gc, delta);
```

If you're using the ParticleEffectPool, you need to obtain an instance of your ParticleEffect and free it back to the pool once it has finished running.

```java
//Getting an instance of your effect
PooledParticleEffect effect = pool.obtain();

...

//Update the effect and restore it to the pool if it has finished running
effect.update(gc, delta);
if(effect.isComplete()) {
	effect.free();
}
```

**Interpolating your Particle Effect**

```java
effect.interpolate(gc, alpha);
```

**Rendering your Particle Effect**

```java
g.drawParticleEffect(effect);
```