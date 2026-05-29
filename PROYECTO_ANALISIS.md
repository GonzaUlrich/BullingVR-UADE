# XR-Interaction-Toolkit-Examples — Análisis del Proyecto

## Stack Tecnológico
- **Unity:** 2022.3.46f1 (LTS)
- **XR Interaction Toolkit:** 3.1.2
- **OpenXR:** 1.14.3
- **Input System:** 1.13.1 (nuevo)
- **Render Pipeline:** URP (Universal Render Pipeline)

---

## Estructura General

El proyecto es un **kit de ejemplos educativos** organizado en "estaciones", cada una demostrando una feature del XRI Toolkit. Hay una escena hub principal (`XRI_Examples_Main.unity`) que conecta a todas las demás.

### Escenas de Ejemplo
| Escena | Contenido |
|--------|-----------|
| `Station_01_Setup_Isolated` | Locomotion (teleport, continuous move) |
| `Station_02_GrabInteractables` | Agarrar y manipular objetos |
| `Station_03_ActivateInteractables` | Interacciones con trigger |
| `Station_04_SocketInteractors` | Snap-to-socket (como puzzle pieces) |
| `Station_08_3D_UI` | Knobs, levers, sliders, botones 3D |
| `Station_09_Physics` | Puertas, física, colisiones |

### Escenas Propias del Proyecto
- `Assets/school/DemoScene/all_.unity` — entorno escolar completo
- `Assets/school/DemoScene/all_objects.unity` — objetos del entorno escolar
- `Assets/VRBullying/Scenes/MainScene.unity` — escena principal del proyecto

---

## Scripts (~66 scripts propios)

### Por categoría
- **Interacción:** grab, activate, socket, gaze, physics, climb
- **UI 3D:** `XRKnob`, `XRJoystick`, `XRSlider`, `XRLever`, `XRPushButton`
- **Locomotion:** `LocomotionManager`, `LocomotionSetup`
- **Analytics:** sistema propio de tracking de interacciones por estación
- **Walkthrough VR:** sistema de tours guiados con waypoints (`Walkthrough`, `WalkthroughStep`, `WaypointCurve`)

### Scripts Globales (`Assets/XRI_Examples/Global/Scripts/`)
| Script | Función |
|--------|---------|
| `InputMediator.cs` | Gestión del input system |
| `InteractionAnimator.cs` | Control de animaciones en interacciones |
| `LocomotionManager.cs` | Manejo del movimiento/locomoción |
| `ObjectReset.cs` | Resetear objetos a posición original |
| `DestroyObject.cs` | Destrucción de objetos |
| `TransformJoint.cs` | Configuración de transform joints |
| `RayAttachModifier.cs` | Modificación de ray interactions |
| `PlayQuickSound.cs` | Reproducción de audio |
| `AutoSocketAttach.cs` | Adjuntar objetos automáticamente a sockets |

### Scripts de Analytics (`Global/Scripts/Analytics/`)
- `XrcAnalytics.cs` — sistema principal
- `XrcAnalyticsUtils.cs` — utilidades
- Tracking por estación: Setup, GrabInteractable, ActiveInteractable, SocketInteractors, Physics, 3D UI

### Scripts de Socket Interactors
- `XRGridSocketInteractor.cs` — sockets en grilla
- `XRLockSocketInteractor.cs` — sockets bloqueados
- `XRInfiniteInteractable.cs` — interacción infinita
- `PerlerMachineController.cs` — máquina de perler beads
- Sistema de llave/cerradura: `IKeychain.cs`, `Key.cs`, `Keychain.cs`, `Lock.cs`

### Scripts de Props/Efectos
- `Breakable.cs` / `Unbreakable.cs` — objetos rompibles
- `OnCollision.cs` / `OnTrigger.cs` — eventos de colisión/trigger
- `TargetRing.cs` — anillos de objetivo

### Scripts de UI 3D (`Assets/XRI_Examples/UI_3D/Scripts/`)
- `XRGripButton.cs`, `XRJoystick.cs`, `XRKnob.cs`
- `XRLever.cs`, `XRPushButton.cs`, `XRSlider.cs`
- Claw Machine: `ClawMachine.cs`, `FlippyDoor.cs`, `UfoAbductionForce.cs`

---

## Prefabs (125+)

### Categorías principales
- **Global/Setup:** XR Origin, Left/Right Controller, TeleportAnchor, LocomotionSettings
- **Grab Interactables:** InstantCube, KinematicCube, VelocityTrackedCube, Mallet, WateringCan
- **Activate Interactables:** Launcher, Lighter, Megaphone
- **Socket Interactors:** SimpleSocket, Battery, Pegs (11 colores)
- **Physics:** Cabinet, Door_Flip, Door_Locked, DoorKey
- **Props:** CandleFlame, PiggyBank_Breakable, SphereProjectile, TargetRing
- **UI 3D:** GripButton, Joystick, Dial, Lever, PushButton, Slider, ClawMachine
- **UI 2D:** Buttons, Toggles, Dropdowns, Modals, Panels, Tooltips
- **Climbing:** Bar, Climbing Wall, holds (Crimp, Foot, Jug, Pinch, Sloper), Ladder
- **Entorno:** ArchLower/Upper, CeilingLight, Platform, Stairs, Water, Waterfall

### Prefabs del Entorno Escolar (`Assets/school/Prefabs/`)
- **Props:** mesas, sillas, lockers, libros, computadoras, parlantes, puertas, pizarrones
- **Road:** piso, camino (doroga), intersección

---

## Assets de Terceros

| Asset | Uso |
|-------|-----|
| **Crazy Minnow Studio SALSA** | Sincronización labial para personajes |
| **FImpossible Creations Eyes Animator** | Ojos que siguen al jugador |
| **FImpossible Creations Look Animator** | Cabeza/cuerpo que sigue al jugador |
| **CC Character Base** | Modelos de personajes (FBX, OBJ) |

---

## Packages (manifest.json)

| Package | Versión | Descripción |
|---------|---------|-------------|
| `com.unity.xr.interaction.toolkit` | 3.1.2 | Framework XRI principal |
| `com.unity.xr.management` | 4.5.1 | Gestión de plugins XR |
| `com.unity.xr.openxr` | 1.14.3 | Soporte OpenXR |
| `com.unity.inputsystem` | 1.13.1 | Nuevo sistema de input |
| `com.unity.render-pipelines.universal` | 14.0.11 | URP |
| `com.unity.textmeshpro` | 3.0.9 | Renderizado de texto |
| `com.unity.timeline` | 1.7.7 | Animación con timeline |
| `com.unity.ai.navigation` | 1.1.6 | NavMesh |

---

## Estadísticas

| Categoría | Cantidad |
|-----------|----------|
| Escenas | 12+ |
| Scripts C# propios | ~66 |
| Scripts de terceros | ~30+ |
| Prefabs | 125+ |
| Archivos de documentación | 14 |

---

## Proyecto Principal: VRBullying + Entorno Escolar

El contenido propio (no del template XRI) está en:
- `Assets/VRBullying/` — escena principal de la experiencia
- `Assets/school/` — entorno escolar con prefabs de muebles, aulas, etc.

La combinación de los assets de SALSA (sincronización labial) y los animadores de ojos/cabeza sugiere que hay personajes NPC interactivos en la experiencia.
