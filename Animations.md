# Animations

Animations are updated by unity in a platform depending way. So we have to manually sync them.

## Adjust your project

Just add a NetworkIdentity component to all game objects with animators which you'd like to keep in sync.

## What does not work?

* It may be possible that animators with special configurations cannot be synchronized, but we have not discovered one of them yet

## How it works

The master sends the current play position of every animator to all clients. They try to adjust the position of their own animators to reach the received time.

### Package

| InputAnimatorMessage |
|---|
| int animatorsLength |
| StoredAnimator[] animators |

### Subpackages

| StoredAnimator |
|---|
| uint networkId |
| float animatorTime |