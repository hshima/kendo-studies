# Footwork and body

> **Question:** How do I move?

## In one sentence

The power of a strike starts at the left foot, so the feet must always be ready to move.

## The idea

### 足さばき (あしさばき - Ashi-sabaki): Footwork

Your feet control the distance, start the strike and keep your balance after it.

```mermaid
graph TD
    %% Global Styling
    classDef foundation fill:#efebe9,stroke:#5d4037,stroke-width:2px,color:#3e2723;
    classDef locomotion fill:#e1f5fe,stroke:#03a9f4,stroke-width:2px,color:#01579b;
    classDef execution fill:#ffebee,stroke:#ef5350,stroke-width:2px,color:#b71c1c;
    classDef warning fill:#fff3e0,stroke:#ffb74d,stroke-width:2px,color:#e65100;

    %% 1. FOUNDATION LEVEL
    Suri["すり足 - Suri-ashi<br>(The Sliding Foundation)"]
    class Suri foundation;

    %% 2. LOCOMOTION LEVEL
    subgraph Locomotion["足さばき - Ashi-sabaki"]
        direction LR
        Okuri["送り足<br>Okuri-ashi<br>(Default Sliding)"]
        Ayumi["歩み足<br>Ayumi-ashi<br>(Cross Walking)"]
        Hiraki["開き足<br>Hiraki-ashi<br>(Diagonal Evasion)"]
        Tsugi["継ぎ足<br>Tsugi-ashi<br>(Left Foot Cheat)"]
    end
    class Locomotion locomotion;

    %% 3. TERMINATION & EXECUTION LEVEL (Compressed Canvas Fix)
    subgraph ExecutionBox
        direction LR
        Fumikomi["踏み込み足<br>Fumikomi-ashi<br>(Explosive Stamping Step)"]
        DatotsuLabel["打突<br>Datotsu<br>(Striking Execution)"]
        
        %% Forces vertical stacking inside a horizontal layout container
        Fumikomi ~~~ DatotsuLabel
    end
    
    %% Apply classes & styles safely
    class Fumikomi execution;
    style ExecutionBox fill:#424242,stroke:#757575,stroke-width:1px,color:#424242;
    style DatotsuLabel fill:none,stroke:none,color:#ffffff;

    %% 4. FOOTWORK SICKNESS
    Itsuku["居付き<br>Itsuki<br>(The Frozen Foot Sickness)"]
    class Itsuku warning;

    %% Structural Flow Connections
    Suri --> Locomotion
    Okuri --> Fumikomi
    Ayumi --> Fumikomi
    Suri -.-> Itsuku

```

**すり足 (すりあし - Suri-ashi)** is the base of all the footwork: the feet slide near the floor. If a foot is high in the air, you cannot change direction or push off.

| Footwork | Movement | Use |
|---|---|---|
| 送り足 (おくりあし - Okuri-ashi) | The right foot leads, the left foot follows at once. The feet do not cross. | The normal step |
| 歩み足 (あゆみあし - Ayumi-ashi) | The feet pass each other, as in normal walking. | A large distance |
| 開き足 (ひらきあし - Hiraki-ashi) | You step to the side and turn to face the opponent. | Evasion and [ōji waza](../4-waza/03-oji-waza.md) |
| 継ぎ足 (つぎあし - Tsugi-ashi) | The left foot comes near the right foot before the attack. | More reach, but you are open during the step |

### 踏み込み足 (ふみこみあし - Fumikomi-ashi): The stamping step

Fumikomi-ashi is part of the strike, not a way to travel. The right foot moves forward near the floor, then stamps at the moment of the strike. It gives the "body" part of [ki-ken-tai-ichi](04-valid-strike.md).

### The left leg

The left leg is the engine. Keep it ready, like a spring.

- **Knee:** Keep the ひかがみ (hikagami), the back of the left knee, extended but not stiff. Do not let it bend and go soft.
- **Heel:** Keep the left heel slightly off the floor.
- **Start:** Push down and back into the floor with the left foot. The hips then move forward.
- **Recovery:** When the right foot lands, bring the left foot forward at once.

### 居付き (いつき - Itsuki): Stuck to the floor

Itsuki is the state where your feet feel "glued" to the floor. The verb is 居付く (いつく - itsuku). It occurs when the weight goes to the heels or the left knee loses its tension. You cannot react, so you are an easy target.

### 体さばき (たいさばき - Tai-sabaki): Body movement

Ashi-sabaki moves the feet. Tai-sabaki moves and turns the whole body.

- **転換 (てんかん - Tenkan), pivot:** Turn the hips and the torso away from the line of attack. Keep the kensen toward the opponent.
- **Turn to face the opponent:** When the opponent passes you, turn at once and face them.
- **体当たり (たいあたり - Tai-atari), body contact:** At close distance, keep the back straight and the hips stable. Then you keep your balance and can continue the attack.

## In practice

- Move the kensen, the feet and the body together when you apply pressure [[imazato-2024, p. 6]](../sources.md#imazato-2024).
- Give regular practice time to suri-ashi. It is far from our daily movements, so it does not come naturally [[imazato-2024, p. 7]](../sources.md#imazato-2024).

## Common mistakes

- The left foot stays behind after the strike.
- The weight goes to the heels.
- The feet lift too high.

## My notes

## Sources

- [imazato-2024](../sources.md#imazato-2024)
