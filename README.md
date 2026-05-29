# DCR3 Evo - AS3 Obfuscated Name Decoder

Obfuscated identifiers use the §-§ prefix/suffix pattern. This file maps every decoded name by class.

---

## RDot.as (constr/rkengine/RDot.as)

| Obfuscated | Decoded | Type | Default | Notes |
|---|---|---|---|---|
| §-__-_-______§ | invM | Number | 10 | Inverse mass (1/m). Set by DCon.prevstart0. Default=10=1/0.1 |
| §-_-_-_-_--_§ | onGround | Boolean | false | True when this dot is in contact with terrain |
| §-_____--_-_-§ | kvibr | Number | 1 | Vibration transfer coefficient |
| §-__--_-_--__§ | prevDx | Number | 0 | dx accumulator from previous step (for instability detection) |
| §-__--_---__-§ | prevDy | Number | 0 | dy accumulator from previous step |
| §-_____--_--§ | instabilityCount | int | 0 | Counts consecutive unstable steps. If >=10 -> addUnstubleDotM |
| §-__-_----_--§ | globalDefaultMass | Number (static) | 0.1 | Default mass for new RDots |
| §----_-_§ | globalDefaultKs | Number (static) | 1 | Default spring coefficient |

---

## RBl.as (constr/rkengine/RBl.as)

| Obfuscated | Decoded | Type | Default | Notes |
|---|---|---|---|---|
| §----____-_-§ | springType | int | 1 | 0=SPRING_NORMAL (triple-zone), 1=SPRING_ONE_SIDED (simple) |
| §--_-_-_-___§ | currentL | Number | 0 | Per-frame actual beam length (updated in prevreset0 each frame) |
| §-_-___-----_§ | restLength | Number | 0 | Rest length computed in prevstart0Bl from dot distance |
| §-___--__----§ | restLength0 | Number | 0 | Backup copy of restLength |
| §-__-_---_-__§ | rdl_m1_rest | Number | 1 | 1/restLength (constant after prevstart0Bl) |
| §-____-___---§ | rdl_m1_rest2 | Number | 1 | Copy of rdl_m1_rest |
| §--__--__-__§ | minLength | Number | 0 | kfs*restLength (lower limit for triple-zone spring) |
| §-_-__-----_§ | maxLength | Number | 0 | kfr*restLength (upper limit for triple-zone spring) |
| §-_____--_-_-§ | kvibr | Number | 0 | Vibration transfer coefficient for this beam |
| §--_--_---__§ | globalDefaultF | Number (static, var) | 1 | Mutable default spring constant |
| §--__--__§ | globalDefaultKtr | Number (static, var) | 0.35 | Mutable default terrain friction |
| §-_------_-_§ | (const 1.0) | Number (static, const) | 1 | One of the static const 10 pair |
| §--_-____-§ | (const 0.35) | Number (static, const) | 0.35 | |
| §-_____-__§ | (const 10) | Number (static, const) | 10 | Unused sentinel constant |
| §-_-_-_-__-_§ | (const 10 b) | Number (static, const) | 10 | Unused sentinel constant |

---

## SCon.as (constr/rkengine/SCon.as)

| Obfuscated | Decoded | Type | Notes |
|---|---|---|---|
| §--_-__--_§ | beams | Vector.<RBl> | The beam array |
| §-_-_-_-_----§ | nbeam | int (getter) | Last valid beam index = beams.length-1 |
| §-___-_-___-§ | graphCommands | Vector.<int> | Draw command codes for drawPath |
| §-____-___--_§ | graphCoords | Vector.<Number> | Draw coordinate pairs for drawPath |

---

## SDots.as (constr/rkengine/SDots.as)

| Obfuscated | Decoded | Type | Notes |
|---|---|---|---|
| §-___---_-§ | dots | Vector.<RDot> | The dot array |
| §-___--_§ | miny | Number | Bounding box minimum y |
| §-_-__-___--_§ | maxy | Number | Bounding box maximum y |

---

## DCon.as (constr/rkengine/DCon.as)

### Static consts/vars
| Obfuscated | Decoded | Type | Value | Notes |
|---|---|---|---|---|
| §-_-___---___§ | DT | Number (const) | 0.03333... | Physics timestep = 1/30 |
| §-____--_§ | MAX_PUSH_RADIUS | Number (const) | 50 | Max push-out cap for stolkStatic |
| §-___------_§ | SPRING_NORMAL | int (const) | 0 | Triple-zone spring mode |
| §-__--___--__§ | SPRING_ONE_SIDED | int (const) | 1 | Simple spring mode |
| §-_-_-_____-§ | SPRING_RIGID | int (const) | 2 | Rigid constraint mode |
| §---_____---§ | dynPlatform | Platform (static var) | null | Currently active dynamic platform |

### Instance fields
| Obfuscated | Decoded | Type | Default | Notes |
|---|---|---|---|---|
| §-____-_---§ | extraDots | Vector.<RDot> | [] | Extra dots not in primary dots array |
| §-_-__--_-__-§ | unknownNum0 | Number | 0 | Unidentified numeric state field |
| §---_--__-__§ | unknownNum1 | Number | 0 | Unidentified numeric state field |
| §----_----_-§ | nbeamown | int | 0 | Own beam count (for multi-body tracking) |
| §-__-_____--_§ | isFixed | Boolean | false | Fixed/static body flag |
| §-_-_---__-_-§ | canStatic | Boolean | true | Whether body can be treated as static |
| §-__-___-_---§ | platformCollisionCount | int | 0 | Platform collision hits per step |
| §--_-__-_§ | baseDot | RDot | null | Dot closest to centroid (set by setBaseDotDCon) |
| §---_-____§ | typevibr | * | 0 | Vibration type index |
| §-____-____-§ | avgVx | Number | 0 | Average velocity x (from reset3Kon) |
| §------_-__-§ | avgVy | Number | 0 | Average velocity y (from reset3Kon) |
| §--_-_--__--§ | unknownNum2 | Number | 0 | Unidentified numeric state field |
| §-_-_-__-_--§ | partitionIndex | int | -1 | Spatial partition list index |
| §-_____-----§ | intersects | Boolean | false | Bounding box intersect flag (for collision culling) |
| §---_-____-_§ | lastCollidedDot | RDot | null | Last dot that had a successful collision response |

---

## RZem.as (constr/rkengine/RZem.as)

| Obfuscated | Decoded | Type | Notes |
|---|---|---|---|
| §--_--__§ | rdl_x | Number | 1/deltaX - multiply by dot.x to get grid index |
| §-__--_-__-_§ | deltaX | Number | deltaX - pixel width of one grid cell |
| §--_--_-___-§ | ys | Number[] | Final composited terrain Y = curveY + manualY + noiseRZem.artY |
| §---_--_-_--§ | curveY | Number[] | Bezier curve height contribution |
| §-___-_____-_§ | manualY | Number[] | Manual terrain editor height contribution |
| §-__--_--_-_-§ | ys4 | Number[] | 4th Y component (zeroed when noiseRZem.random is true) |
| §-__-------_§ | artType | Number[] | Stone/art object type (0=NONE, 1=BOOST) |
| §-__---_----_§ | artY | Number[] | Stone/art Y position (-999999 = empty slot) |
| §-___--_-_-§ | artState | Number[] | Stone/art state |
| §--_----_-_-§ | art3 | Number[] | Additional art data (3) |
| §-__-__-_----§ | art4 | Number[] | Additional art data (4) |
| §-__----_-__§ | art5 | Number[] | Additional art data (5) |
| §--_--_-_--§ | art6 | Number[] | Additional art data (6) |
| §------_-_§ | art7 | Number[] | Additional art data (7) |
| §---___-_-_-§ | art8 | Number[] | Additional art data (8) |
| §-__-_--_____§ | x0 | Number | Left wall x coordinate [custom port field] |
| §-__-_--_--§ | borderCells | int | Number of cells to skip at each terrain edge (= 86) |
| §-__-_--_-__§ | borderX | Number | = borderCells * deltaX |
| §-_-_-_-_---_§ | zemCurve | ZemCurve | Bezier curve editor for terrain control points |
| §-__-__§ | noiseRZem | NoiseRZem | Procedural noise generator |
| §-__----___-§ | kflagmoney | Number | Coin flag density |
| §----___---§ | deltagaz | Number | Gas ramp rate |
| §-______--___§ | beggaz | Number | Initial gas amount |
| §-__---_-___§ | deltagazmin | Number | Min gas delta |
| §-__-_-----__§ | deltagazmax | Number | Max gas delta |
| §------__--§ | deltazakmin | Number | Min brake delta |
| §-___-_--__--§ | deltazakmax | Number | Max brake delta |
| §-____----_§ | zatiks | Number[] | 16 speed threshold values (from createZatiks) |
| §-_----_-__-§ | checkpointData | any[] | Checkpoint tracking data |
| §---_--___-_§ | tempVec | Number[] | Internal scratch vector |
| §-__---__-_--§ | MAX_ART_Y | Number (static const) | 1000 |
| §----_--__-§ | EMPTY_ART | int (static const) | -999999 (no art sentinel) |
| §-__----__---§ | HALF | Number (static const) | 0.5 |
| §-______--_-_§ | stoneTypeNames | Array (static) | ['NONE', 'BOOST'] |

### Key Methods (RZem.as)
- `setZemInts(n)`: deltaX = n, borderX = borderCells * deltaX
- `clear()`: zeros all arrays for i=0..nzem; calls noiseRZem.clear(nzem)
- `setResY(i)`: ys[i] = curveY[i] + manualY[i] + noiseRZem.artY[i]
- `setCurveY(prevX, prevY, nextX, nextY)`: linear interp fill of curveY[start..end], calls setResY
- `resetCurveYLP(leftX, rightX)`: zeros curveY region, recomputes ys without curveY
- `reAddY()`: recompose all ys from three components
- `resetY()`: like reAddY but if noiseRZem.random, zeros curveY/manualY/ys4 first
- `setArt(x, y, type, state)`: places stone at cell index int(x/deltaX + 0.5)
- `addCheckpoint()`: extends all vectors by 86 (max 50 checkpoints)
- `removeCheckpoint()`: shrinks all vectors by 86 (min 5*86)
- `createZatiks()`: fills 16 speed thresholds; k = kflagmoney * 0.75; v_m = sqrt(k / (8*m^2))
- `getTekZatik(v)`: binary search in zatiks for speed tier
- `noiseZemYToManual()`: absorbs noise into manual, clears noise

---

## NoiseRZem.as (constr/rkengine/NoiseRZem.as)

| Obfuscated | Decoded | Type | Notes |
|---|---|---|---|
| §-__--____-_-§ | artY | Number[] | Per-cell height output; read by RZem.setResY |
| §-________-__§ | octaves | NoiseOctave[] | Stack of octave noise layers |
| §-__-____-__§ | noiseParam | NoiseParam | Optional envelope that scales summed output |
| §-_________§ | random | Boolean | If true: use setRandomNumbers instead of setNumbers |

### Key Methods (NoiseRZem.as)
- `clearOctaves()`: creates one inactive default octave (active=false)
- `clear(nzem)`: zeros artY[0..nzem]
- `prevGenerate(nzem)`: fills number tables for all octaves (must call before generate)
- `generate(nzem)`: sums active octaves for i=1..nzem-2, multiplies by noiseParam if set
- `fromXML(el, nzem)`: parses XML, restores octaves, calls prevGenerate then generate

---

## NoiseOctave.as (constr/rkengine/NoiseOctave.as)

| Obfuscated | Decoded | Type | Default | Notes |
|---|---|---|---|---|
| §-?§ | numbers | Number[] | [] | Pre-computed noise sample table (len = floor(nzem/wave) + 6) |
| §-?§ | intType | int | INT_CUBIC=0 | Interpolation mode |
| §-?§ | dopType | int | DOP_NORMAL=0 | Post-processing distortion mode |
| §-?§ | active | Boolean | false | Must be true to contribute to terrain |
| §-?§ | noise | Boolean | true | If false, use noiseAmplitude directly with no spatial noise |
| §-?§ | smooth | Number | 0 | Blend factor toward neighbour average [0..1] |
| §-?§ | prime | int | 0 | Index into PRIMES[] for hash multiplier |
| §-?§ | otherOctave | int | -1 | Reference octave index (-1 = none) |
| §-?§ | saveNumbers | Boolean | false | If true, save/load numbers[] in XML |
| §-?§ | bezier_k | Number | 0.2 | Bezier breakpoint k (bezierKComp = 1-k = 0.8) |
| §-?§ | noiseWave | NoiseParam | null | Controls wavelength |
| §-?§ | noiseAmplitude | NoiseParam | null | Controls amplitude |
| §-?§ | noiseLimit | NoiseParam | null | Optional limiter |

### IntNoise formula (NoiseOctave.as) - CRITICAL
- `n ^= n<<13`
- `step = imul(imul(n,n), PRIMES[prime]) + 789221`
- `result = (imul(step, n) + 1376312589) & 0x7FFFFFFF`
- Returns: `1.0 - result / 1073741824.0`
- MUST use Math.imul for 32-bit overflow

### Cubic_Interpolate coefficients (NOT Catmull-Rom)
- A = p4 - p3 - p1 + p2
- B = 2*p1 - 2*p2 + p3 - p4
- C = p3 - p1
- D = p2

### PRIMES array: 109 values starting 10009..11059 (all prime numbers in that range)

---

## ZemCurve.as (constr/rkengine/ZemCurve.as)

| Obfuscated | Decoded | Type | Notes |
|---|---|---|---|
| §---_-___-§ | sdots | SDots | Control-point container |
| (inline) | zem | RZem | Reference back to terrain data |
| (inline) | prevMidDot | {x,y} | Scratch object for midpoint before current dot |
| (inline) | nextMidDot | {x,y} | Scratch object for midpoint after current dot |
| §-_------__§ | DEFAULT_STEP | Number (const) | 28 - matches deltaX; used as arc-length divisor |

### Key Methods (ZemCurve.as)
- `newDot(x, y)`: sorted insert; returns null if x < dots[0].x (x before first control point)
- `sort()`: sorts sdots.dots by x ascending using orderSort comparator
- `calcZemForCurveInd(i)`: requires 1<=i<=ndot-1; computes midpoints, arc length, calls calcZemForCurve
  - arcLen = 0.5 * dist(dots[i-1], dots[i]) + dist(dots[i], dots[i+1])  (NOTE: second term is FULL distance, not half)
  - count = floor(arcLen / 28)
- `calcZemForCurve(p0, p1, p2, count)`: quadratic Bezier; calls zem.setCurveY when dx > deltaX AND not first AND not near end
- `resetZemCurveLP()`: calls zem.resetCurveYLP with midpoints of first-pair and last-pair
- `getCoordB(t, p0, p1, p2)`: (1-t)^2*p0 + 2*t*(1-t)*p1 + t^2*p2



## World.as (constr/World.as)

| Obfuscated | Decoded | Type | Value | Notes |
|---|---|---|---|---|
| §---_--__§ | g | Number (static var) | 0.004 | Gravity constant (scales up by mass in reset1PlavnFG) |

---

## CommonStateHelper (pages/CommonStateHelper.as)

| Obfuscated | Decoded | Notes |
|---|---|---|
| flag (static var) | instabilityFlag | Set to true by DCon.addUnstubleDotM when car diverges |

---

## Platform.as (constr/rkengine/Platform.as)

### Static constants
| Obfuscated | Decoded | Type | Value | Notes |
|---|---|---|---|---|
| §-----_-_-§ | MAX_BEAMS | int (const) | 8 | Max beams per strip side |
| §----__-§ | MAX_ANGLE_DEG | Number (const) | 80 | Degree offset for strip geometry width |
| §-___-__-_--_§ | DEFAULT_KD | Number (const) | 0.4 | Default friction coefficient |

### Instance fields
| Obfuscated | Decoded | Type | Default | Notes |
|---|---|---|---|---|
| §-__-_---_--§ | texname | String | "" | Texture name |
| §-----_---_§ | inScene | Boolean | false | True when visual is in Phaser scene |
| §-_-_--_---§ | initDone | Boolean | false | True after init() called |
| (none) | osn | RBl | new RBl() | Spine beam (center axis from d0 to d1) |
| (none) | platf0 | SCon | new SCon() | Strip on one side of the platform |
| (none) | platf1 | SCon | new SCon() | Strip on the other side |
| (none) | kd | Number | 0.4 | Terrain friction coefficient |
| (none) | color | uint | (from CMain.levels) | Platform fill color |
| (none) | alpha | Number | 1 | Platform alpha |
| (none) | visual | GPlatform | GPlatform(this) | Renderer |

### CMain field paths used by Platform
| Path | Meaning |
|---|---|
| CMain.levels.§-_-_--______§ | Array of level config objects |
| CMain.levels.§-_-_--______§[i].§--_-_____-_§ | Color field on level config |
| CMain.wc.§-_-__-____§ | Current level index |

### Key Methods (Platform.as)
- `copy()`: deep-copies osn endpoints + all inner dots; rebuilds platf0/platf1 strips
- `plAddtoAlldotbl(adb)`: registers all 3 SCons + osn.d0/d1/osn into AllDotBl index
- `pltoXML(adb)`: serializes {id, canstat, texname, typevibr, kd, col, alpha, osn:{ind}, main, platf0, platf1}
- `plfromXML(adb, xml)`: restores all fields; kd clamped 0..0.5; calls fromXML on self + both strips; then setBaseDot
- `setBaseDot()`: finds dot in this DCon closest to midpoint of osn.d0/d1; sets this.baseDot
- `buildPlatform(x0,y0,x1,y1)`: creates d0->d1 spine (osn, active=false); builds 4 placeholder inner dots via strip0/strip1 SCons; call changeCoordsPlatform() to set real geometry
- `changeCoordsPlatform(x0,y0,x1,y1,perp)`: sets dots[0..1] to raw positions; computes inner dots[2..5] with HALF_WIDTH=8/sin(80deg) at angles +-80/100 deg + perpendicular offset; applies perp offset to d0/d1 LAST
- `buildCircle(cx,cy,r,numSides)`: center->right spine; bottom arc in platf0 (angles PI+i*PI/N); top arc in platf1 (angles i*PI/N); spokes from center to every arc dot
- `changeCoordsCircle(cx,cy)`: translates all dots by (cx-dots[0].x, cy-dots[0].y)
- `init()`: removeFromScene; visual.init(); initDone=true
- `addToScene()`: if initDone: removeFromScene; visual.draw; visual.addToScene; inScene=true
- `removeFromScene()`: if inScene: visual.removeFromScene; inScene=false

### AllDotBl.ts rename note
- `allBeams` was renamed to `allBls` in AllDotBl.ts to match the IAllDotBl interface used by RBl.toindXML and SCon.fromXML

### RZem.ts missing fields (added)
- `artState2: number[]` - secondary stone state (§--_--_-_--§ = Vector.<int> in AS3)
- `get invDeltaX()` - alias for rdl_x (1/deltaX)
- `ys4: any[]` - untyped Array in AS3; holds sub-arrays per layer when setLayersY is called

---

## PartPicture.as (constr/machine/PartPicture.as)

| Obfuscated | Decoded | Type | Notes |
|---|---|---|---|
| (param1) | type | int | Part type identifier |
| (param2) | bmd | HTMLCanvasElement\|null | Bitmap data for the custom image |
| (param3) | tag | int | Unique tag ID for this custom picture |
| (param4) | hash | string | Base64 PNG hash for deduplication |
| (param5) | name | string\|null | Optional user-given name |

### Key Methods (PartPicture.as)
- `getHashBase64()`: returns hash string (base64-encoded PNG data)
- `toXML()`: serializes to `<pic tag="N" hash="..." name="..." bmd="compressedPNG"/>`
- `fromXML(el)`: restores tag, hash, name, bmd (PNG decode via PNGDecoder)

---

## ParDes.as (constr/machine/ParDes.as)

### Static type constants
| Constant | Value | Meaning |
|---|---|---|
| PD_MASS | 801 | Part mass parameter |
| PD_HARDNESS | 804 | Structural hardness |
| PD_ENGINE | 1 | Engine power |
| PD_MAX_TORQUE | 2 | Max engine torque |
| PD_MAX_SPEED | 3 | Max engine speed |
| PD_FRICTION | 100 | Wheel friction |
| PD_STIFFNESS | 200 | Shock spring stiffness |
| PD_DAMPING | 201 | Shock damping coefficient |
| PD_ANGLE | 300 | Angle joint angle |
| PD_LEN | 400 | Length parameter |
| PD_RAD | 401 | Radius parameter |
| PD_TURBINE | 500 | Turbine thrust |
| PD_REDUCER | 600 | Reducer ratio |
| PD_WEIGHT | 800 | Weight value |
| PD_BOUNCINESS | 802 | Bounce coefficient |
| PD_TENSION | 803 | Tension value |
| PD_KFLEX | 900 | Flex coefficient |
| PD_KFLEX2 | 901 | Secondary flex coefficient |

### Instance fields
| Obfuscated | Decoded | Type | Notes |
|---|---|---|---|
| (param1) | type | int | Parameter type (one of the PD_* constants) |
| §-____-§ | lowValue | Number | Minimum value at level 1 |
| §-____--§ | highValue | Number | Maximum value at max level |
| §-_-_--_§ | upgDes | IPartDescForParDes | Parent PartDescription back-reference |

### Key Methods (ParDes.as)
- `getY(x, x0, x1, y0, y1)`: linear interpolation
- `getValueCurve(level, param2)`: 4-segment S-curve between lowValue and highValue
  - Uses quarter points; y1/y2/y3 are inflection targets shifted by up to 1.0*inc
  - param2=15 is the standard range used in game
- `getValueSFlat(level)`: calls getValueCurve with param2=15
- `getValue(level)`: calls getValueSFlat
- `getHighValue()`: returns highValue
- `sv(low, high)`: setter - sets lowValue and highValue, returns this (for chaining)
- `setName(name)`: sets display name

---

## PartDescription.as (constr/machine/PartDescription.as)

### Instance fields
| Field | Type | Notes |
|---|---|---|
| type | int | Part type (matches ParDes.PD_* group) |
| basePrice | int | Base purchase cost |
| priceScale | Number | Price scaling factor |
| additionalCost | int | Fixed extra cost added to getFullPrice |
| amountBought | int | How many of this part the player has bought |
| name | String | Display name |
| pars | ParDes[] | Upgrade parameter list |
| upgPars | UpgDes[] | Upgrade descriptor list |
| maxAmountInMachine | int | Max instances allowed in one car |
| maxAmountPerSide | int | Max instances per side of car |
| isUnique | Boolean | If true, only one allowed |
| defaultLevel | int | Level new parts start at |
| isFlip | Boolean | Whether part has a flipped variant |
| partLimit | PartLimit | Placement restrictions |

### Key Methods (PartDescription.as)
- `addPar(type, low, high)`: creates ParDes, appends to pars[]
- `addUpgradePar(id, min, max, step, price)`: creates UpgDes, appends to upgPars[]
- `getMidLength()`: finds UpgDes with id=UpgDes.MAX_LENGTH (10000); returns its mid-level value
- `getPriceOfNewPart()`: base price formula using amountBought
- `getFullPrice(level, skipLength)`: sums all UpgDes costs; if skipLength=true, skips id=MAX_LENGTH but NOT id=MAX_RAD(4001)
  - Formula: sum(upgDes.getFullPrice(level)) + additionalCost + priceScale * max(0, basePrice + amountBought)^2

### CMain global reference
- `declare const CMain: { levels: any }` - used for level-dependent part pricing

---

## PartsPictures.as (constr/machine/PartsPictures.as)

### Static fields
| Obfuscated | Decoded | Type | Notes |
|---|---|---|---|
| §-____-_-___-§ | pivotSizes | Map<number, SDot> | Expected bitmap dimensions {x:w, y:h} per part type |
| §-_____--__-§ | pivotPoints | Map<number, SDot> | Pivot anchor as fraction of size {x:fracX, y:fracY} |
| §-__--______§ | maxCustomCount | Map<number, int> | Max user-uploaded pictures per part type |
| §-__--_-_-__-§ | nextTag | int = 1000 | Base tag value for all custom images |
| §--__--__--§ | skinNamesByType | Map<number, string[]> | Ordered skin code names per part type |
| §-___--_-_§ | charSets | Map<string, Map<number,string>> | Costume sets: setName -> {bodyPartType -> skinCode} |
| §---_--_--§ | allSets | string[] | Ordered list of all costume set names |
| §--__-_-__--§ | displayNames | Map<string, string> | Human-readable name for each skin code |
| §-_--____-_§ | skinOrderByType | Map<number, Map<string,number>> | Sort index per skin code per part type |

### Instance fields
| Obfuscated | Decoded | Type | Notes |
|---|---|---|---|
| §-__-__-_-_-_§ | pictures | Map<number, PartPicture[]> | Custom PartPicture lists keyed by part type |
| §-_-_-_--__§ | tagMap | Map<Part, number> | Temp map used during fromXMLAdd to remap tags |

### Part/Machine field cross-references
| Class | Obfuscated | Decoded | Notes |
|---|---|---|---|
| Part | §-_----__---§ | pictureTag | int; -1 = no custom image |
| Machine | §-_--___-_-_§ | partsByType | Dictionary: type -> Part[] |
| Machine | §-________---§ | allParts | Array of all Part instances |

### getSpriteNameFromType - CORRECTED mapping
| Type | Sprite name | Notes |
|------|-------------|-------|
| 1001 | "Head" | |
| 1002 | "Body" | |
| 1003 | "ArmUp" | |
| 1004 | "ArmDown" | also type 6 |
| 1005 | "LegUp" | |
| 1006 | "LegDown" | |
| 0 | "seat" | |
| 3 | "engine" | direct return (NOT 11) |
| 11 | "reducer" | falls through break to "reducer" |
| 1 | "frame" | |
| 4 | "shock" | |
| 10 | "air_shock" | |
| 6 | "ArmDown" | same as 1004 |
| 7 | "turbine" | |
| 2, 12 | "wheel" | |
| other | null | |

### Key Methods (PartsPictures.as)
- `loadDefault()`: initializes all static Maps (call once at startup)
- `createSeatPics()` / `createFramesPics()` / `createWheelsPics()` / `createCharacterPics()` / `createSetsPics()`: populate skinNamesByType, skinOrderByType, displayNames, charSets, allSets
- `getSpriteNameFromType(type)`: returns atlas region prefix string
- `getSkinCode(type, index)` / `getSkinName(skinCode)` / `getDefcRegionName(skinCode, type)`: skin lookup helpers
- `prepareSpriteForBmd(graphics, type, scale)`: draws invisible guide lines to force correct bounding box
- `createBmdFromSprite(sprite, type, scale)`: calls prepareSpriteForBmd + BMPSprite.getBMD
- `isBmdSizeCorrect(bmd, type)`: returns true if null or dimensions match pivotSizes[type]
- `getBmd(type, tag)` / `getPP(type, tag)` / `getPPByHash(type, hash)`: lookup by tag or hash
- `getArOfPPs(type)`: copy of all PPs for a type
- `loadANewImageForParts(part, bmd, hash, name)`: get-or-create array; sort if existed; getFreeCustomTag; create PP; return tag
- `loadANewImageForMan(manPart, type, bmd, hash, name)`: same as above + sets manPart.pictureTagsMan[type]
- `getFreeCustomTag(type)`: scans [nextTag..nextTag+maxCustomCount]; returns first unused; -1 if all full
- `removeExcessBmds(machine)`: removes PPs no longer referenced by any part on machine
- `toXML()` / `fromXML(xml)` / `fromXMLAdd(machine, xml)`: XML serialization
- `addANewImageToPictures(machine, pp)`: merges one PP; deduplicates by hash
- `resetTagsIfPpNotExists(machine)`: resets pictureTag/-TagsMan to -1 if PP no longer in store

---

## BaseES.as (§-_-___-_-__§/BaseES.as)
Abstract base class for MachineEditor state machine states.

| Obfuscated | Decoded | Type | Notes |
|---|---|---|---|
| §--__-_§ | me | MachineEditor | Owning editor reference |
| §---_--_-_§ | EV_MOUSEMOVE | int=0 | Event code constant |
| §-_-___------§ | EV_MOUSEDOWN | int=1 | Event code constant |
| §---_----§ | EV_MOUSEUP | int=2 | Event code constant |
| §-__--_-__-§ | EV_ESCAPE | int=3 | Event code constant |
| §-_-___-___-§ | EV_DELETE | int=4 | Event code constant |
| §---__-__§ | EV_SELL | int=5 | Event code constant |
| §--_---_-_§ | EV_WHEEL_UP | int=6 | Event code constant |
| §-_-____-_-_§ | EV_WHEEL_DOWN | int=7 | Event code constant |

### Methods
- constructor(param1: MachineEditor): sets me = param1
- init(): empty override stub
- onEvent(param1: int): empty override stub

---

## MachineEditor.as (constr/machine/MachineEditor.as)
Car editor / garage logic controller. Drives a BaseES state machine (ES0 default, ESOther when placing).

### Static constants
| Obfuscated | Decoded | Value | Notes |
|---|---|---|---|
| §---___-_§ | ME_ALLOC_RADIUS | 18 | Snap radius for search_DotToReplace |
| §---_---_---§ | ME_PART_RADIUS_SM | 9 | Hover search radius (small parts) |
| §-_-_---____§ | ME_DOT_RADIUS | 18 | Dot search radius |
| §----_-_--_-§ | ME_PART_RADIUS_3DOT | 30 | 3-dot part search radius |
| §-----___§ | ME_MIN_MOVE | 5 | Min move distance before abort (px) |

### Instance fields
| Obfuscated | Decoded | Type | Notes |
|---|---|---|---|
| §--_-__-_--_§ | currentState | BaseES | Active editor state (ES0 or ESOther) |
| §---__--_-__§ | prevState | BaseES | Previous state (stored in changeState) |
| §-_-___----__§ | stateDefault | ES0 | The idle/default state |
| §--_-----_-§ | stateOther | ESOther | The part-placing state |
| §-__--___--§ | errorPart | Part | Part showing a limit/error highlight |
| §-_--__--__§ | hoveredDot | RDot | Dot under cursor snap threshold |
| §-_--_____§ | hoveredPart | Part | Part under cursor (hover highlight) |
| tekdot | tekdot | RDot | Currently snapped structural dot |
| §----_---§ | savedDot0X | Number | Saved dot.x before failed move |
| §-_-__----__-§ | savedDot0Y | Number | Saved dot.y before failed move |
| §---__-_§ | dragOffsetX | Number | Drag offset from tekPart.dot0 to mousedown |
| §---_-_-__-§ | dragOffsetY | Number | Drag offset from tekPart.dot0 to mousedown |
| §-___-_----_§ | selectedDescr | PartDescription | Part description chosen from palette |
| §-__-_----_-§ | prevDescr | PartDescription | Previous selectedDescr |
| §-_-_-___--__§ | draggedPart | Part | Part currently being dragged |
| §--_-__--__§ | isMovingPart | Boolean | True while camera panning |
| mouseX | mouseX | Number | Current mouse X in editor coords |
| mouseY | mouseY | Number | Current mouse Y in editor coords |
| §-_-____-§ | mouseDownX | Number | Mouse X at last mousedown |
| §----_-__-_§ | mouseDownY | Number | Mouse Y at last mousedown |
| §-__-_-_-_-__§ | prevMouseDist | Number | Accumulated drag distance |
| §-_-___-____§ | isAddingDot | Boolean | True when cursor is in editor editing zone |

---

## ES0.as (§-_-___-_-__§/ES0.as)
Default/idle editor state. Handles hover, drag, dot-drag, camera pan, zoom, delete, sell.

### Instance fields
| Obfuscated | Decoded | Type | Notes |
|---|---|---|---|
| §-____-_-__§ | panStartX | Number | editorSprite.mouseX at pan start |
| §-_-__-_-__--§ | panStartY | Number | editorSprite.mouseY at pan start |

### CMain paths decoded in ES0
| Path | Decoded meaning |
|---|---|
| CMain.§-_-_-_-§ | CMain.isPremium |
| CMain.§-__--_-____§[16] | Auto-unhook feature flag |
| CMain.§-____---_§ | CMain.scene |
| CMain.§-____---_§.§-_-_--_____-§ | scene.editorSprite |
| CMain.§-____---_§.§-___---_---_§ | scene.camera |
| CMain.§-____---_§.§-___---_---_§.§-_-______-_§ | camera.scale |
| CMain.§-____---_§.§-___---_---_§.§-_-_____----§ | camera.worldX |
| CMain.§-____---_§.§-___---_---_§.§-__-_-____--§ | camera.worldY |
| CMain.§----______§.pEdit.§-_-__-----__§.update() | leftWindow.update() |
| CMain.§----______§.pEdit.§-__-_-___--§.update() | rightWindow.update() |
| CMain.§----______§.pEdit.§-_-_---§.updateAutoUpgradeDot() | upgradePanel.update() |
| CMain.§-__--___-_-_§.playHook() | sounds.playHook() |
| CMain.§---__-_-_-_§ | partCreationCounter |

### Key methods
- init(): machine.resetAllowedDotsToMove()
- on_mousemove(): update hoveredDot/hoveredPart; pan camera; set cursor
- on_mousedown(): pick up dot or part; else start pan
- on_mouseup(): drop part (process alloc snaps, tryToHookTrans); or drop dot (snap)
- on_del(): delPart(hoveredPart ?? draggedPart); onCancel(); update UI
- on_sell(): delPart(draggedPart); onCancel(); update UI
- on_wheel_up/down(): camera.increase()/decrease()
- tryToHookTrans(): snap engine transDot to nearby trans endpoint
- tryToUnhook(part): detach shared dots by creating fresh RDots + sdots.newdot()
- tryMoveDotTo(dot, x, y): move dot; revert on error
- tryMoveTekdot(): move tekdot to mouse; slide along beam on length error; else 5px step

---

## Machine.as (constr/machine/Machine.as)

### Core collections
| Obfuscated | Decoded | Type | Notes |
|---|---|---|---|
| §-_----_--__§ | allDotBl | AllDotBl | Master dot+beam registry for serialization |
| §-_---___-__§ | sdots | SDots | Common dots shared across parts |
| §-________---§ | parts | Array | Flat list of all parts, sorted by sortParts() order |
| §-_--___-_-_§ | partsByType | Array[13] | Each slot is the typed part array for that type index |

### Part type arrays (partsByType[0..12])
| Obfuscated | Decoded | Type index |
|---|---|---|
| §--__--__-_-§ | manParts | 0 |
| §-___--__-__-§ | frameParts | 1 |
| §-__---__--§ | wheelParts | 2 |
| §-_--_-_----§ | engineParts | 3 |
| §-__-_-_--__§ | shockParts | 4 |
| §--_-----_--§ | transParts | 5 |
| §-____--_-_--§ | spoilerParts | 6 |
| §-__--__---§ | turbineParts | 7 |
| §-__---____--§ | angleShockParts | 8 |
| §--__--___§ | angleLockParts | 9 |
| §-___-----_-_§ | airShockParts | 10 |
| §----__--_§ | reducerParts | 11 |
| §-__-_-_-_§ | psParts | 12 |

### Physics/transform fields
| Obfuscated | Decoded | Type | Notes |
|---|---|---|---|
| §-_-_---_-_-§ | supports | Supports | Wheel ground-contact support objects |
| §-___-____-_§ | partsPictures | PartsPictures | Sprite/picture assignments per part |
| §--__--_--§ | prevCenter | SDot | Previous frame center of mass |
| §-----_-_--_§ | velocityVec | SDot | Velocity vector (world space) |
| §--__-____§ | speed | Number | Current scalar speed |
| §---___---§ | inertia | Number | Rotational inertia for frame moment |
| §-_-__--__-__§ | allowedDots | SDots | Dots the user may drag/snap to |
| §---_-__§ | saveCarInfo | SaveCarInfo | Persistent save data for this car |
| §-_--___-__§ | markGyperClusters | MarkGyperClusters | Rigid-cluster analysis helper |

### Bounding box dots
| Obfuscated | Decoded |
|---|---|
| §-____-____§ | leftRDot |
| §-___-_-_____§ | rightRDot |
| §-_-__--____-§ | topRDot |
| §-___------_-§ | bottomRDot |

### Identity / metadata
| Obfuscated | Decoded | Default |
|---|---|---|
| §-__-___--__§ | creatorId | -1 |
| §---_-_--§ | creatorName | "" |

### Input boolean flags
| Obfuscated | Decoded |
|---|---|
| §-_--__-----§ | leftTurn |
| §-__-__--___§ | rightTurn |
| §-_-_____---_§ | braking |
| §-___--__-_--§ | boosting |
| §--_-_-_____§ | hopping |
| §------_--_-§ | shooting |
| §-----___-§ | flipping |

### Presence / state flags
| Obfuscated | Decoded | Notes |
|---|---|---|
| §-----___-__§ | hasTurbines | Set when any turbine part exists |
| §----__--_-§ | hasSpoilers | Set when any spoiler part exists |
| §-__-----_§ | multipleWheels | True when getMoreThanOneWheel() |
| §--_-___--§ | defaultTrueFlag | Initialized true; purpose TBD |

### Auto-upgrade work vars
| Obfuscated | Decoded |
|---|---|
| §--_--_§ | bestPart |
| §-_______-___§ | bestPartIndex |

### sortParts order (critical for render/collision layering)
Trans(5) -> Frame(1) -> AngleLock(9) -> AngleShock(8) -> Reducer(11) -> Engine(3) -> Spoiler(6) -> Turbine(7) -> Man(0) -> Wheel(2) -> PS(12) -> Shock(4) -> AirShock(10)

### Key formulas
- inertia: `0.0001353729524840937 * Math.pow(torque/7496, 0.82) * 7496`
- setFrameMoment: `force = inertia * moment / (2*(leverCons.nbeam+1)) / 90` applied perpendicularly to each lever beam d0/d1
- resetVugRot: `vugrot = ((d1.vx-d0.vx)*ny - (d1.vy-d0.vy)*nx) * rdl_m1 * rdl_m1` on manPart.osnbl

### toXML structure
```
<Machine v="3" color="..." creatorid="..." creatorname="...">
  [allDotBl.toXMLalldotbl1() output]
  <Parts><Part t="..." .../></Parts>
  <Pictures>...</Pictures>
</Machine>
```

---

## CreateConStruct.as (constr/machine/CreateConStruct.as)

| Obfuscated | Decoded | Notes |
|---|---|---|
| §--_-____---§ | gravCon | DCon for gravity center |
| §-______-_---§ | manDotCon | DCon for man/rider dots |
| §---_-_-__§ | leverCons | DCon for lever beams (frame moment) |
| §----__-_-_§ | fourthCon | DCon fourth constraint group |

---

## ESOther.as (§-_-___-_-__§/ESOther.as)
Part-placing state. Active when user picks a part from the palette.

### Methods
- init(): machine.resetAllowedDotsToReplace(tekPart.dot0)
- on_mousemove(): clear hover/alloc; setVisible(isAddingDot); tryMoveTekpart(); searchForPartAllocDots()
- on_mousedown(): if !isAddingDot: onCancel. If !buyPart: onCancel. Else snap dot2/dot0/dot1; playHook; changeTekItem; showDMoney; onCancel; update UI
- on_mouseup(): empty
- on_cancel(): leftWindow.update()
- on_del(): onCancel(); leftWindow.update(); upgradePanel.updateAutoUpgradeDot()
- onUpgradeDescr(): tekPart.init(); setVisible(false); addToScene(); setNewParams()
- onEvent(): dispatches 0-4 only (no sell or scroll)

---

## Part.as (constr/machine/§-_-----__§/Part.as) - Base class for all part subclasses

### Key decoded fields (corrections and additions)
| Field | Type | Default | Notes |
|-------|------|---------|-------|
| solidToMan | Boolean | false | When false, leverCons is nulled in createCon (§-_-___-__§) |
| connectedToMan | Boolean | false | Set by Machine during constraint graph traversal; distinct from solidToMan (§---______§) |
| flag3 | Boolean | false | (§---______§ was previously guessed as flag3 - CORRECTION: this is connectedToMan) |

### calculateHeadDot0() naming
- Base class method is `calculateHeadDot0()` (NOT `calculateHeadDot()`)
- EnginePart and ManPart both override this method as `calculateHeadDot0()`
- FramePart and ShockPart use vertical dot1 offset (y-axis); Engine/Man use horizontal (x-axis)
- WheelPart has no dot1 and does NOT override this method

---

## ManPart.as (constr/machine/§-_-----__§/ManPart.as)

### Instance fields
| Obfuscated | Decoded | Type | Default | Notes |
|---|---|---|---|---|
| (allocated) | allocDot | RDot | new RDot() | Head/torso apex dot; used for ktr assignment |
| (inline) | bodyDots | SDots | new SDots() | Container of 6 body segment dots (ktr=2 each) |
| (inline) | bodyDcon | DCon | new DCon() | Constraint group for body spring beams |
| (inline) | headDcon | DCon | new DCon() | Constraint group for head triangle beams |
| (inline) | refBl2 | RBl | new RBl() | Reference beam for body springs |
| (inline) | avgVelDot0 | RDot | new RDot() | Velocity tracking dot 0 |
| (inline) | avgVelDot1 | RDot | new RDot() | Velocity tracking dot 1 |
| (inline) | avgVelDot2 | RDot | new RDot() | Velocity tracking dot 2 |

### Parameter mappings (from PartsManager.as)
| Param ID | Decoded name | Getter | Range | Notes |
|----------|-------------|--------|-------|-------|
| 841 | manParam841 | flipTorqueHigh | 40-60 | High rotation torque for flip |
| 842 | manParam842 | (internal) | unknown | Used internally in reset logic |
| 843 | manParam843 | flipSpeedThreshold | 0.002-0.003 | Angular velocity cutoff for torque switch |
| 844 | manParam844 | flipTorqueLow | 15-30 | Lower torque value for flip |
| 846 | manParam846 | (internal) | unknown | |
| 847 | manParam847 | (internal) | unknown | |

### Getters
| Getter | Returns | Notes |
|--------|---------|-------|
| body | bodyDots (SDots) | The 6-dot body segment container |
| head | allocDot (RDot) | The head/torso apex dot |
| flipTorqueHigh | params.get(841) | High rotation torque (range 40-60) |
| flipSpeedThreshold | params.get(843) | Angular velocity cutoff (range 0.002-0.003) |
| flipTorqueLow | params.get(844) | Lower torque value (range 15-30) |

### Dot offset direction
- dot1 = new RDot(dot0.x + getMidLength(), dot0.y) -- HORIZONTAL offset (same as EnginePart)

### calculateDot(dot, p2, p3) - perpendicular direction
- Uses NEGATIVE half-pi: `HALF_PI = -Math.PI / 2`
- angle - (-PI/2) = angle + PI/2 -- NOTE: sign is opposite to FramePart/ShockPart

### Body dot hardcoded positions (calculateBodyDots)
| Index | p2 | p3 | Notes |
|-------|----|----|-------|
| 0 | 104 | 31 | |
| 1 | 127 | -52 | |
| 2 | 43 | -25 | |
| 3 | 60 | -126 | |
| 4 | 72 | -69 | |
| 5 | 135 | -82 | |

### createCon() - dot registration rules
- dot0 and dot1 are NOT registered in leverCons (unlike FramePart/ShockPart/EnginePart)
- allocDot goes into gravCon, manDotCon, fourthCon, AND bodyDcon (4 DCons)
- oscBl (spine beam) IS registered in leverCons
- Head triangle beams (dot0-allocDot, allocDot-dot1) go into headDcon

### Body spring beam override values
| Beam | kfs | f | kfr | fr | Notes |
|------|-----|---|-----|-----|-------|
| bodyDots[3] <-> allocDot | 0 | 1 | 1 | 0 | |
| bodyDots[0] <-> allocDot | 0 | 1 | 1 | 0 | |
| bodyDots[0] <-> bodyDots[3] | 0 | 1 | 1 | 0.1 | Slight friction |
| bodyDots[2] <-> allocDot | 0 | 2 | 1 | 0 | Stiffer than others |

---

## WheelPart.as - createLeverCon() (decoded from line 1390)

```typescript
createLeverCon(param1: SCon): void {
    this.wheelSCon = new SCon();
    for (let i = 0; i <= param1.nbeam; i++) {
        const bl = param1.beams[i]!;
        if (bl.provDot(this.wheelDcon.centerDot!)) {
            this.wheelSCon.newbl(bl);
        }
    }
}
```
- Resets wheelSCon (§-___-___--§)
- Collects beams from param1 (leverCons DCon) that connect to wheelDcon.centerDot (hub)
- RBl.provDot() returns boolean - true if beam connects to the given dot
