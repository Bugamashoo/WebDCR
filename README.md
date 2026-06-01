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

### Additional decoded fields (RZem.as - this session)
| Obfuscated | Decoded | Notes |
|---|---|---|
| §-__--_--_-_-§ | tempVec | Undo buffer - stores copy of manualY |
| §-_----_-__-§ | zemLayers | Array of terrain layer vectors built by createRandomZemLayers |
| §---_--___-_§ | avgYs | 3-point averaged copy of ys; used by deltaUklon filter |

### CRITICAL - JPEXS Stack Semantics (verified)
- `§§push(§§pop() - §§pop())` = push(NEXT - TOP) = push(deeper_element - top_element)
  - Matches AVM2 `subtract`: pops value2 (top), pops value1 (deeper), pushes value1-value2
  - JPEXS writes "first_pop - second_pop" but first pop IS the top (value2), result = value1-value2
- Same for division: NEXT / TOP
- Addition/multiplication are commutative so order doesn't matter for those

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
- `getNZemCheckpoints()`: returns floor(nzem/86) - 3 (NOT just floor(nzem/86))
- `saveUndo()`: tempVec[i] = manualY[i] for i=0..nzem
- `undo()`: swap manualY[i] <-> tempVec[i] for i=0..nzem; then reAddY()
- `resetManual()`: zero all manualY, call resetY()
- `resetManualByX(x0, x1)`: normalize range, zero manualY cells, call setResY each
- `setManualY(x, y)`: i = round(x/deltaX); manualY[i] = y - curveY[i] - noiseRZem.artY[i]; setResY(i)
- `setManualIntervalY(x0, y0, x1, y1)`: NOTE signature is (x0,y0,x1,y1) NOT (x0,x1,y0,y1)!
  Lerps desired y from (x0,y0) to (x1,y1); formula: manualY[i] = y0 + (i*deltaX-x0)*slope - curveY[i] - noise[i]
- `setXFunc(x0, x1, func)`: calls func(x) at every terrain cell between x0 and x1, step = CMain.wc.rzem.deltaX
- `getAverageArray(vec)`: 3-point sliding average; endpoints copied verbatim
- `manualAverage()`: averages all interior manualY cells (1..nzem-1)
- `manualAverageByX(x)`: 3-point average at single cell
- `manualEffectByX_rough0(x)`: alternate +/-0.5 based on cell index parity
- `manualEffectByX_random0(x)`: manualY[i] += 5*(random-0.5)
- `manualEffectByX_cos0(x)`: manualY[i] += 2*cos(0.5*i)
- `manualEffectByX_cos1(x)`: manualY[i] += 2*cos(0.1*i)
- `addZemUr(k)`: ys[i] += k for all i (bypasses manualY decomposition)
- `addZemLP(dir)`: dir>=0 shifts ys LEFT by 1; dir<0 shifts RIGHT by 1
- `retIndZem(i)`: clamp i to [0, nzem]
- `retIndZemX(x)`: retIndZem(round(x/deltaX))
- `getArtPosition(typeId, dx, nmax)`: search artType[] for typeId; return SDot(i*deltaX+dx, artY[i])
- `createRandomDraws()`: avgYs = getAverageArray(ys); createStonesAndClouds(); createRandomZemLayers()
- `createStonesAndClouds()`:
  - art3-art8.length = nzem+1
  - Every 8 cells: stone at i+rand_offset; art3[j]=1, art4[j]=ys[j]+35+1000*r, art5[j]=2+25*r
  - Every 15 cells: cloud at i+rand_offset; art6[j]=1, art7[j]=ys[j]-800-2400*r, art8[j]=15+15*r
- `createRandomZemLayers()`: zemLayers=[]; for each CMain.wc.zemLayerDefs[i]: make Number[] vec; run all filters
- `filterZemLayer(layerIdx, vec, layer, filterIdx)`: dispatch on filter.type:
  - 10 = addGZFilter_H(vec, ys, h)
  - 20 = addGZFilter_H(vec, zemLayers[layerIdx-1], h)
  - 30 = addGZFilter_H(vec, vec, h)
  - 40 = addGZFilter_RandomH(vec, vec, h)
  - 50 = loop int(h) times: setGZFilter_AverageH(vec, vec)
  - 60 = addGZFilter_deltaUklon(vec, avgYs, h)
  - 70 = addGZFilter_LimCos(vec, vec, h)
  - 80 = addGZFilter_Cos(vec, vec, h)
- `addGZFilter_H(out, src, h)`: out[i] = src[i] + h
- `addGZFilter_RandomH(out, src, h)`: out[i] = src[i] + h * random()
- `addGZFilter_deltaUklon(out, src, h)`:
  - For i=0..nzem-1: slope = src[i+1]-src[i]; delta = h*sqrt(1+slope^2/deltaX^2)-h; capped at 500
  - out[i] += delta
- `addGZFilter_Cos(out, src, h)`:
  - phase = i/2; cycle = floor((phase+pi/2)/(2*pi)); amp = cycle%2==0 ? 2.5 : 1.0
  - out[i] = src[i] + h * amp * cos(phase)
- `addGZFilter_LimCos(out, src, h)`: same as Cos but cosine clamped to [-amp*0.2, amp*0.2]
- `setGZFilter_AverageH(out, src)`: out[i] = getAverageArray(src)[i]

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

## Session findings - Machine.ts build fix (109 errors -> 0)

### PartDescription.ts field name corrections
| Wrong name used | Correct field | Notes |
|---|---|---|
| `upgradeLevels` (array) | `upgDescList: UpgDes[]` | Array of upgrade descriptors for this part type |
| `upgradeLevels[id]` (lookup) | `upgDesByKey.get(id)` | Map lookup by upgrade ID |
| `upgLevels` (as array) | `upgLevels: UpgradeLevels` | This is the level tracker, NOT the descriptor list |

### PartDescription.ts new fields added
| Field | Type | Default | Decoded from |
|---|---|---|---|
| `numDots` | int | 2 | Number of structural dots (2 or 3) |
| `hasCustomColor` | Boolean | false | Whether part supports per-instance color |
| `isStrongFrame` (getter) | Boolean | type === 1 | Used for leverCon stiffness in setFrameMoment |
| `hasSignDot` (getter) | Boolean | isUpgradable | Parts with a "sign dot" = same parts that are upgradable |
| `isAngle` (getter) | Boolean | type === 8 or 9 | Angle shock/lock part - triggers updateAdjacentShocks |

### Part.ts new fields and corrections
| Field | Type | Notes |
|---|---|---|
| `minMass: number` | 0 | Minimum mass floor for this part |
| `customColor: boolean` | false | Whether part has a user-chosen color |
| `nearPartLine(px,py,radius): number` | corrected signature | Returns distance from point to part segment, or -1 if outside radius. Previous port had wrong 4-arg signature returning RDot. |
| `get inMachine()` | boolean | Alias: dot0 !== null |
| `get d0()` | RDot or null | Alias for dot0 (satisfies IPartLike) |
| `get d1()` | RDot or null | Alias for dot1 (satisfies IPartLike) |
| `get idle()` | boolean | Alias for isSolid (satisfies IPartLike) |

### IPartLike.ts type corrections
| Field | Old type | Correct type | Reason |
|---|---|---|---|
| `osnbl` | `RBl` | `RBl \| null` | Parts may have no beam yet |
| `getOtherDot()` return | `RDot` | `RDot \| null` | Dot may not exist |

### Machine.ts field name corrections
- `upgradeLevels` -> `upgDescList` in getPartToAutoUpgrade / canBuyAutoUpgrade
- `upgradeLevels[n]` lookup -> `upgDesByKey.get(n)` in canBuyAutoUpgrade
- `manPart!: ManPart` (definite assign) -> `manPart: ManPart | null = null` (nullable, since clear() sets null)
- `partThirdDot` does NOT exist - was a porter error; only `partSecDot` exists in AS3

### WheelPart.ts createLeverCon parameter fix
- Original parameter was `SCon`; Machine passes `DCon | null` (leverCons)
- Fixed by duck-typing: `{ nbeam: number; beams: (RBl|null)[] }` - both SCon and DCon satisfy this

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


---

## AngleShockPart.as - FULLY DECODED & PORTED

**Output:** dcr3-web/src/machine/parts/AngleShockPart.ts
**Class hierarchy:** extends BaseAnglePart

**Key differences from AngleLockPart:**
- kFriction = 10 + ratio * 190 (range 10-200 vs AngleLock 2.5-50)
- kVibrEff = kVibr0 * refOsnBl.f (not fixed 0.1)
- Saves prevAngle BEFORE recomputing angle each step
- NO reflection clamp on dangle (AngleLock has clamp at +-PI/2)
- kVibr0 = getParam(825, -1) in resetParams()
- setParam(804) clamps to [lowValue(804), highValue(804)], sets params[804] + refOsnBl.f

**Obfuscated field map:**
- kVibrEff: vibration efficiency = kVibr0 * refOsnBl.f
- kFriction: kinetic friction limit 10-200
- springForce: current torque spring force
- prevAngle: angle saved before recomputation
- kVibr0: base vibration coefficient from param 825
- dangle: angular displacement from rest angle

---

## ReducerPart.as - FULLY DECODED & PORTED

**Output:** dcr3-web/src/machine/parts/ReducerPart.ts
**Class hierarchy:** extends BaseAnglePart with motor behavior

**Key mechanics:**
- Uses IDENTICAL spring+damper to AngleLock (kFriction 2.5-50, kVibrEff=0.1)
- updateTurn() modifies angleBase each frame by clamped delta
- Right turn (key X=88): angleBase += clamp(power - dangle, 0, speed)
- Left turn (key C=67): angleBase -= clamp(power + dangle, 0, speed)
- power = max angular travel; speed = max step per frame; dangle = current displacement
- setParam(872): clamp to [lowValue(872), getParam(871)]; set speed and params[872]

---

## TurbinePart.as - FULLY DECODED & PORTED

**Output:** dcr3-web/src/machine/parts/TurbinePart.ts
**Class hierarchy:** extends Part directly (NOT PSPart)

**Key mechanics:**
- Applies thrust force (fx, fy) to dot0 each physics frame
- totalAngle = angle + angleOffset + PI (faces backward by default)
- If machine.speed < maxSpeed: use full power; else use powerSlowed = 0.1 * power
- Keys V=86 (right) / B=66 (left) animate angleOffset at 60 deg/s
- No update() method - Machine calls reset(true) directly
- addMass: dot0.m += 8 (fixed bonus) + both dots += mass/90 * max(90,length) / 2

**Field map:**
- power (param 871): full thrust force
- powerSlowed: reduced thrust = 0.1 * power
- maxSpeed (param 872): speed threshold for power reduction
- angle_edit (param 851): rest angle in editor
- angleOffset: accumulated animated rotation offset
- fx: x-component of thrust force this frame
- fy: y-component of thrust force this frame

---

## SpoilerPart.as - FULLY DECODED & PORTED

**Output:** dcr3-web/src/machine/parts/SpoilerPart.ts
**Class hierarchy:** extends Part directly (NOT PSPart)

**Key mechanics:**
- Computes aerodynamic drag force = 0.075 * speed^2 * size perpendicular to surface
- dragForce capped at 1.8 when machine.gravParam < 42 (low-gravity mode)
- sizeRatio persists normalized size fraction across resetParams() calls
- windDir = osnbl.normal rotated by angleOffset
- Force applied to BOTH dot0 and dot1
- setParam(853): clamp to [lowValue(853), getParam(852)]; sizeRatio = (size - lo) / (max - lo)
- resetParams: setParam(853, lo + (max - lo) * sizeRatio) restores size from ratio
- addMass: both dots += mass/90 * max(90,length) / 2 (no fixed bonus unlike TurbinePart)

**Field map:**
- size (param 853): spoiler surface area
- sizeRatio: normalized [0,1] size fraction
- angle_edit (param 851): rest angle in editor
- angleOffset: rotation offset animated by turn keys
- windDir: surface normal rotated by angleOffset
- dragForce: drag force magnitude this frame
- force: drag force vector
- parallelVel: velocity parallel to windDir
- perpVel: velocity perpendicular to windDir
- normPerpDir: normalized drag direction

---

## AirShockPart.as - FULLY DECODED & PORTED

**Output:** dcr3-web/src/machine/parts/AirShockPart.ts
**Class hierarchy:** extends Part directly

**Key mechanics:**
- Like ShockPart but with gradual-extension stretch mode (isStretch)
- updateRl() called each frame to manage osnbl.restLength:
  - Stretch mode: increment by minRestLen each frame until maxStretchLen
  - Rigid mode: floor restLength at naturalLen (prevent spring shortening)
- maxStretchLen = naturalLen * osnbl.kfr computed at createCon time
- Key Z=90 toggles stretch mode (key0)
- Uses dedicated dcon (DCon) for vibration, same pattern as ShockPart
- setNewParams: setParam(826, 0.3), setParam(804, 1.3), setParam(827, getParam(829)), key0=90
- param 826 = kfs; param 827 = kfr (upper=getParam(829)); param 804 = pistonRatio cosmetic
- addMass ASYMMETRIC: dot0.m += scaledMass/2, dot1.m += scaledMass (2:1 ratio)

**Field map:**
- kVibr0 (param 825): base vibration coefficient
- pistonRatio: cosmetic piston display ratio = 0.66 + 0.2475 * norm (NEVER read in physics)
- dcon: dedicated DCon for vibration physics
- shockMode: operating mode (int)
- naturalLen: rest length at createCon time
- maxStretchLen: naturalLen * osnbl.kfr
- minRestLen (param 828): restLength increment per frame in stretch mode
- fixKey: prevents key-triggered state changes when true
- isStretch: true = gradual extension mode active
- dot0: body attachment point (param4 in constructor)
- dot1: wheel attachment point (param5 or new RDot)

## DCon.ts - Dynamic Collision Methods (added this session)

### New fields added to DCon class:
- id: int = 0  (collision group; §id§; 0 = vehicle body, non-zero = platform group)

### New static callback:
- DCon.onPlayStolk: ((dot,dx,dy,relVx,relVy) => void) | null  (maps CMain.§-__--___-_-_§.playStolk)

### New PlatformLike interface fields:
- platformCollisionCount: number (§-__-___-_---§)
- id: number (§id§)

### Private static helpers:
- vnutrim(val, a, b, margin): boolean  - checks val in [min(a,b)-margin, max(a,b)+margin]; inlined MyMath.vnutrim
- footOnOsn(dot, osn, kd=0.2): {x,y}  - clamped perpendicular foot-point of dot projected onto osn beam; kd=0.2 inset margin

### Private instance methods:
- stolkDynamic(dot: RDot, bl: RBl, kFactor=0.5): boolean  (§stolkDynamic§)
  * Dynamic collision response: dot vs. moving beam
  * Computes signed perp dist (positive = left/above beam, negative = below)
  * If dist <= 5: computes interpolation weight t along beam
  * Friction impulse: if dispPerp < 0 (dot sliding into beam), apply -bl.ktr * dispPerp impulse
    - 0.5 to dot, 0.25 to each beam endpoint
    - Guard: |tanVx| >= |frx| to avoid reversing tangential direction
  * Position correction: if dist < 0 (dot below beam)
    - pushX = beamDy * (-dist) * rdl_m1; pushY = -pushX * beamDx / beamDy
    - kFactor to dot; 0.5*(1-kFactor)/(w - w*t + t*t) to each beam endpoint
    - Clamp scale: if -dist > 5, scale = 5/(-dist), else 1.05
    - Velocity correction using reduced mass formula (1.2x)
    - Calls DCon.onPlayStolk for collision sound
  * Sets this.lastCollidedDot = dot on hit

- provDynamic(dot: RDot, bl: RBl): boolean  (§provDynamic§)
  * Just checks if dot is below beam (signed dist < 0)
  * No corrections applied

### Public methods added:
- reset2KorrDynPlatforms(platforms: PlatformLike[], kFactor=0.5): void
  * AABB overlap check (this vs platform) using miny/maxy/minx/maxx
  * Self-collision guard: (id===0 && this !== platform) || id !== platform.id
  * Per-dot: strip selection via osn cross product; then vnutrim ±15 range check
  * Calls footOnOsn, sleva checks, then stolkDynamic
  * On hit: sets both this.intersects=false, platform.intersects=false; increments both platformCollisionCount

- prov2KorrDynPlatform(platform: PlatformLike): RBl | null
  * Same structure as reset2KorrDynPlatforms but no corrections applied
  * On collision: sets DCon.dynPlatform = platform; returns the colliding beam
  * Returns null if no collision

- prov2KorrDynPlatforms(platforms: PlatformLike[], except: DCon | null = null): RBl | null
  * Iterates platforms, skips 'except', calls prov2KorrDynPlatform on each
  * Returns first non-null result

- reset2KorrDynBridges(bridges: DCon[]): void
  * Bridge AABB uses bridge.miny - 100 (100-unit overhead tolerance)
  * Only checks dots with collision === true
  * Per-beam: checks if dot.x is within beam's X range (vnutri, no margin)
  * Calls stolkDynamic with default kFactor (0.5)
  * On hit: this.intersects=false, both platformCollisionCount++, dot.tb=true

- prov2KorrDynBridges(bridges: DCon[]): boolean
  * Same AABB as reset2KorrDynBridges
  * No collision guard on dot.collision
  * Calls provDynamic (not stolkDynamic)
  * Returns true if any dot is below any bridge beam

### Key formula: foot-point projection on osn beam (clamped, kd=0.2):
  if osn.nx != 0:
    fpx = (osn.ny2 * d0.x + osn.ny * osn.nx * (dot.y - d0.y) + osn.nx2 * dot.x) * rdl_m1^2
    clamped to [d0.x + kd*nx, d1.x - kd*nx] (with direction flip for nx < 0)
    fpy = d0.y + (ny/nx) * (fpx - d0.x)
  else:
    fpx = d0.x; fpy = dot.y; clamped to [d0.y + kd*ny, d1.y - kd*ny]

---

## Cluster.as (constr/machine/Cluster.as)

### Instance fields
| Obfuscated | Decoded | Type | Default | Notes |
|---|---|---|---|---|
| §-______---_§ | clusterInd | int | 0 | Index of this cluster in the solidClusters[] array |
| §-___-__-_--§ | tbDotCount | int | 0 | Count of "marked" dots (set by setTbDotsCountAndIncTb) |
| (none) | dots | RDot[] | [] | All dots belonging to this cluster |
| (none) | isTb | boolean | false | True once cluster has been committed to a gyper cluster |

### Key methods
- `addDot(dot)`: add dot to this.dots if not already present
- `mergeWith(other)`: copies all dots from other into this cluster
- `setTbDotsCountAndIncTb()`: counts dots with gyperClusterInd != -1; if count >= 2, sets isTb = true
- `checkIfTb(machine)`: if isTb and unassigned dots in solidToMan path -> set solidToMan; return true
- `setTbGyper(gyperCluster, machine)`: sets gyperClusterInd on all dots in cluster; called by MGC.markGyperClusterRecurr
- `checkIfTbGyper(gyperCluster, machine)`: called by MGC.markClustersOneIter; expands gyper cluster membership; returns true if changed
- `updateSignDots()`: marks boundary dots (sign dots) between clusters

### Critical fixes applied (session 106)
1. setTbGyper machine param changed from ClusterMachineLike to GyperMachineLike | null
2. checkIfTbGyper machine param changed from ClusterMachineLike to GyperMachineLike | null
3. Bug fix: inside setTbGyper, call was `machine.addDot(dot, machine)` -> corrected to `gyperCluster.addDot(dot, machine)`

---

## MarkSolid.as (constr/machine/MarkSolid.as)

### Overview
Static utility class. Computes solid clusters (rigid body connectivity groups) and marks solidToMan
for each part/dot in the physics frame. Uses flag1+isBeamLike parts as the connectivity space.

### Key algorithm: setSolidToMan(machine)
```
frameDots = getConnectedFrameCommonDots(machine)  // isBeamLike parts
frameDots.setpar_dot("lastNumCluster", -1)
frameDots.setpar_dot("isSign", false)
for all parts: part.clusterNum = -1          // unconditional reset
solidClusters = []
for each flag1+isBeamLike part with clusterNum==-1:
    setClusterFromPart(machine, part, clusterCount++, frameDots, solidClusters)
mergeClustersByAngleLocks(solidClusters)     // types 9, 8, 11
setSignDots()                                // flag1+isBeamLike
for each cluster: cluster.updateSignDots()
markTbDots(machine.manPart, frameDots, solidClusters)
markPartsIfTb(machine)
```

### Flood-fill: setClusterFromPart
```
frameDots.setpar_dot("tb", false)
setTbDot(part.dot0, clusterNum, clusters)
setTbDot(part.dot1, clusterNum, clusters)
part.clusterNum = clusterNum
while markTbOneIter(machine, frameDots, clusterNum, clusters): {}
// final pass: flag1+isBeamLike with clusterNum==-1 whose dot0.tb or dot1.tb -> assign clusterNum
```

### markTbOneIter (MarkSolid version)
- Uses `machine.getThisDotFrameParts(dot)` (isBeamLike neighbor lookup)
- Marks a dot if >= 2 connected isBeamLike parts have their other end already marked

### mergeClustersByAngleLocks
- Checks type 9 (AngleLock), 8 (AngleShock), and 11 (Reducer) parts
- Merges solid clusters connected by angle-constrained parts

### markTbDots
```
machine.sdots.setpar_dot("tb", false)
frameDots.setpar_dot("lastNumCluster", 0)
solidClusters[manPart.clusterNum].setTb()
while markClustersOneIter(machine, frameDots, solidClusters): {}
```

### setTbDot (static)
- Sets dot.tb = true
- Creates Cluster at clusters[clusterNum] if null; sets clusterInd = clusterNum
- Calls cluster.addDot(dot)
- DOES NOT set lastNumCluster (confirmed from AS3 lines 470-503)

### Key filter differences
| Step | MarkSolid filter |
|------|-----------------|
| frameDots source | flag1 + isBeamLike |
| cluster seeds | flag1 + isBeamLike |
| markTbOneIter neighbor | getThisDotFrameParts (isBeamLike) |
| mergeClustersByAngleLocks | types 9, 8, 11 |
| markTbDots seed | manPart (setTb(), not setTbGyper) |

---

## MarkGyperClusters.as (constr/machine/MarkGyperClusters.as)

### Overview
Instance class (not static). Builds gyper clusters (rigid DFS connectivity groups used for replay
recording). Seeds from flag1+isWheel parts; uses isBeamLike dots for the frameDots connectivity
space (same as MarkSolid).

### Constructor
- Takes `machine: MGCMachine` (= MSMachine & GyperMachineLike)
- Fields: `machine`, `clusterCount: number`, `gyperClusters: GyperCluster[]`

### Key algorithm: setGyperClusters()
```
frameDots = getConnectedFrameCommonDots()   // isBeamLike parts (SAME as MarkSolid)
frameDots.setpar_dot("lastNumCluster", -1)
frameDots.setpar_dot("isSign", false)
for ALL parts (unconditionally): part.clusterNum = -1
solidClusters = []; clusterIter = 0
for each flag1+isWheel part with clusterNum==-1:
    setClusterFromPart(part, clusterIter++, frameDots, solidClusters)
mergeClustersByAngleLocks(solidClusters)    // type 9 ONLY (not 8 or 11)
setSignDots()                               // flag1+isBeamLike (SAME as MarkSolid)
for each cluster: cluster.updateSignDots()
markTbDots(frameDots, solidClusters)
```

### setClusterFromPart differences from MarkSolid
- Seed filter: flag1+isWheel (not isBeamLike)
- markTbOneIter uses getThisDotStrongFrameParts (isWheel neighbor lookup, not isBeamLike)
- Final pass: flag1+isWheel parts (not isBeamLike)
- All other structure identical

### mergeClusters (CRITICAL: 3 steps)
1. keepCluster.mergeWith(removeCluster)
2. For flag1+isBeamLike parts: if clusterNum==removeInd -> clusterNum=keepInd   [NOT isWheel]
3. For ALL parts: if clusterNum >= removeInd -> clusterNum-- (shift down)
4. For clusters[removeInd+1..end]: cluster.clusterInd--
5. clusters.splice(removeInd, 1)

### markTbDots (builds GyperClusters via DFS)
```
machine.sdots.setpar_dot("gyperClusterInd", -1)
clusterCount = 0; gyperClusters.length = 0
for each solidCluster: solidCluster.isTb = false
gc = addGyperCluster(clusterCount, machine.manPart.dot0); gc.isRoot = true
markGyperClusterRecurr(machine.manPart, frameDots, solidClusters)

// Loop 1: flag1+isWheel parts with unassigned dot0
for each flag1+isWheel part:
    if part.dot0.gyperClusterInd == -1:
        gc = addGyperCluster(clusterCount, part.dot0); gc.isRoot = true
        markGyperClusterRecurr(part, frameDots, solidClusters)

// Loop 2: flag1+secondFlag parts with any unassigned dot
for each flag1+secondFlag part:
    if dot0.gyperClusterInd == -1: loc6 = dot0
    elif dot1.gyperClusterInd == -1: loc6 = dot1
    else: loc6 = null
    if loc6 != null:
        gc = addGyperCluster(clusterCount, loc6); gc.isRoot = true
        loc6.gyperClusterInd = clusterCount; gc.addDot(loc6, machine); clusterCount++
```

### addGyperCluster(ind, centerDot)
```
if gyperClusters[ind] != undefined: return gyperClusters[ind]
gc = new GyperCluster(); gc.ind = ind; gc.centerDot = centerDot
gyperClusters[ind] = gc; return gc
```
- Get-or-create pattern (no clusterCount increment inside this method)

---

## EndRaceModalWindow.as (UI/modal/universal/EndRaceModalWindow.as)

**Constructor:** `(stage, param2=restartFn, param3=editFn, param4=mapFn)`
- `onEdit()` calls `editFn` (param3)
- `onRestart()` calls `restartFn` (param2)
- `onMap()` calls `mapFn` (param4)

**showEndRace signature (11 params):**
```
showEndRace(playerName, distanceM, timeSec, airTimeCount, flipCount, coinsDist, coinsAir, coinsFlip, isDistRecord, isJumpRecord, isNewLevel)
```

**SP text fields (§--_-_-___--§ embedded MovieClip):**
| Obfuscated | Decoded | Notes |
|---|---|---|
| sp.§-____----_-_§ | sp.tfTotal | "total" label |
| sp.§-___§ | sp.tfCoinsTotal | "+ N coins" |
| sp.§-_-_-___---§ | sp.tfCoinsDistance | distance coins |
| sp.§--___---__-§ | sp.tfCoinsAir | air time coins |
| sp.§-_-_--___---§ | sp.tfCoinsFlip | flip coins |
| sp.§---____--__§ | sp.tfDistanceInfo | "{N}m  distance  (HH:MM:SS:MS)" |
| sp.§---__--_-_§ | sp.tfAirCount | "{N} x air_time" |
| sp.§--_--_--___§ | sp.tfFlipCount | "{N} x flip" |
| sp.§-_-__---§ | sp.tfDistRecord | "distance_record" (hidden initially) |
| sp.§-__-_-__--_-§ | sp.tfJumpRecord | "jump_record" (hidden initially) |
| sp.§-_-_--____§ | sp.tfStatus | status text (new level, etc.) |
| sp.§----_-__---§ | sp.editBtnPlaceholder | edit/garage button position |
| sp.§-_-_-____-_-§ | sp.restartBtnPlaceholder | restart button position |
| sp.§-_-___-___--§ | sp.mapBtnPlaceholder | map/menu button position |

**Keyboard guards:** `getTimer() > showTime + 1000` - Space key blocked for 1 second after dialog appears
- Space = onEdit (with 1000ms guard)
- R = onRestart
- M = onMap

**Show position:** `show(800/2, 115, 2, 3)` = x-centered at 400px, y-top at 115px

---

## LoadPictureModallWindow.as (UI/modal/mid_window/LoadPictureModallWindow.as)

**Constructor:** `(stage, part: Part, machine: Machine)`

**Key field name decode:**
| Obfuscated | Decoded | Notes |
|---|---|---|
| §--_---_----§ | sp | SpLoadPicture embedded MovieClip |
| machine.§-___-____-_§ | machine.partsPictures | PartsPictures instance |
| part.§-_----__---§ | part.pictureTag | current skin tag for this part |
| §-__-_____---§ | PNGEncoder | Flash terrynoya.image.PNG encoder class |
| PartsPictures.§-__--_-_-__-§ | PartsPictures.BASE_TAG | base offset for user skin tags |
| PartsPictures.§--__--__--§ | PartsPictures.opponentSkins | Dict of opponent skin codes by type |
| PartsPictures.§-_--____-_§ | PartsPictures.opponentTagMap | Dict mapping skinCode to tag |

**Methods:**
- `createBmp()` - draws current skin to preview BitmapData
- `getItemName(pp)` - returns `pp.name + "_" + (pp.tag - BASE_TAG)`
- `createComboItems()` - builds dropdown with Default + user skins + opponent skins
- `on_choose(event)` - selects skin; fullVersion check before opponents (always pass in web)
- `onSave()` - PNG encode -> download as file
- `onLoad()` - file picker for PNG, size-validated, MD5-hashed, loaded via loadANewImageForParts
- `onFileLoaded()` - PNGDecoder -> size check -> MD5 hash -> loadANewImageForParts
- `onCancel()` - removeExcessBmds() + GMachine.reinitPart(part)
- `onHelp()` - shows TutorialModalWindow with SpHelpTutPic slides

**Note:** Original uses Flash MD5 for dedup hash. Web port uses FNV-1a fallback (LoadPictureModal.ts `_md5Hex()`). If cross-platform hash parity needed, add `js-md5` package.

---

## LoadPictureManModallWindow.as (UI/modal/mid_window/LoadPictureManModallWindow.as)

**Constructor:** `(stage, machine: Machine)` - handles ALL 6 body parts

**Body part type codes:**
| Type | Name |
|------|------|
| 1001 | Head |
| 1002 | Torso |
| 1003 | Shoulder |
| 1004 | Wrist |
| 1005 | Haunch |
| 1006 | Calf |

**Key field name decode:**
| Obfuscated | Decoded | Notes |
|---|---|---|
| §--_---_----§ | sp | SpLoadPictureMan embedded MovieClip |
| §--____--_--§ | bitmaps | Dict: type -> Bitmap preview per body part |
| §--_-_--_-__§ | combos | Dict: type -> ComboBox per body part |
| §-_____---_-§ | comboItemsMap | Dict: type -> Array of items per body part |
| §-____----__§ | characterCombo | Global character skin set selector ComboBox |
| §-__--_------§ | characterItems | Array of {label, setCode} for character combo |
| §---_----_--§ | fileRef | FileReference for file loading |
| PartsPictures.§---_--_--§ | PartsPictures.characterSkinSets | Array of skin set codes |

**Key methods:**
- `initPartOfBody(type)` - init preview + combo + save/load buttons for one body part
- `createBmp(type)` - creates preview from `GManPart(machine.manPart.visual).createPictureManBmd(type)`
- `createComboItems(type)` - builds Default + user + opponent skin items for a body part
- `createCombo(type)` - ComboBox at sp["butReset" + spriteName].x/y position
- `on_choose(event)` - `event.currentTarget.tag` = body part type; applies chosen skin
- `on_chooseCharacter()` - applies full skin set to ALL body parts at once
- `onSave(type)` - PNG encode + download for specific body part
- `onLoad(type)` - file picker for specific body part
- `onFileLoaded(event)` - PNG decode + size validate + hash + loadANewImageForParts for manPart
- `onCancel()` - removeExcessBmds + close
- `onHelp()` - shows TutorialModalWindow with SpHelpTutPic slides

**SP sprite name pattern:** `sp["res" + spriteName]`, `sp["butSave" + spriteName]`, `sp["butLoad" + spriteName]`, `sp["butReset" + spriteName]`
where `spriteName` is the body part name (Head, Torso, Shoulder, Wrist, Haunch, Calf)

---

## PortCompletion Status (Modal Files)

| AS3 Source | Output TS | Status |
|---|---|---|
| UI/modal/BaseModalWindow.as | src/ui/modal/BaseModalWindow.ts | DONE |
| UI/modal/universal/OkNoModalWindow.as | src/ui/modal/OkNoModalWindow.ts | DONE |
| UI/modal/universal/LevInfoModalWindow.as | src/ui/modal/LevInfoModalWindow.ts | DONE |
| UI/modal/universal/TutorialModalWindow.as | src/ui/modal/TutorialModalWindow.ts | DONE |
| UI/modal/universal/ChooseColorWindow.as | src/ui/modal/ChooseColorWindow.ts | DONE |
| UI/modal/universal/InGameMenuModalWindow.as | src/ui/modal/InGameMenuModalWindow.ts | DONE |
| UI/modal/universal/Help0ModalWindow.as | src/ui/modal/Help0ModalWindow.ts | DONE |
| UI/modal/universal/Help1ModalWindow.as | src/ui/modal/Help1ModalWindow.ts | DONE |
| UI/modal/universal/EndRaceModalWindow.as | src/ui/modal/EndRaceModalWindow.ts | DONE (this session) |
| UI/modal/mid_window/LoadPictureModallWindow.as | src/ui/modal/LoadPictureModal.ts | DONE (this session) |
| UI/modal/mid_window/LoadPictureManModallWindow.as | src/ui/modal/LoadPictureManModal.ts | DONE (this session) |
| UI/modal/FullVersionModalWindow.as | src/ui/modal/FullVersionModal.ts | DONE (this session) |
| UI/modal/GetCoinsModalWindow.as | src/ui/modal/GetCoinsModal.ts | DONE (this session) |
| UI/modal/LevelRestrictionsModalWindow.as | src/ui/modal/LevelRestrictionsModal.ts | DONE (this session) |
| UI/modal/UnlockTrackWindow.as | src/ui/modal/UnlockTrackWindow.ts | DONE (this session) |

## PortCompletion Status (Non-modal Files)

| AS3 Source | Output TS | Status |
|---|---|---|
| Opponents.as | src/Opponents.ts | DONE |
| Game.as | src/Game.ts | DONE |
| UI/LeftWindow.as | src/ui/LeftWindow.ts | DONE |
| UI/RightWindow.as | src/ui/RightWindow.ts | DONE |
| UI/MidWindow.as | src/ui/MidWindow.ts | DONE |
| UI/UpgradeString.as | src/ui/UpgradeString.ts | DONE (getter added) |
| GRecorder.as | src/GRecorder.ts | DONE (verified 1:1; getMachineMinY uses conStruct.dots vs AS3 sdots - functionally equivalent) |
| pages/BasePage.as | src/scenes/BasePage.ts | DONE |
| pages/MenuManager.as | src/scenes/MenuManager.ts | DONE |
| pages/CommonStateHelper.as | src/scenes/CommonStateHelper.ts | DONE |
| pages/pageMainMenu.as | src/scenes/MainMenu.ts | DONE (pageMainMenu extends BasePage; MainMenu Phaser scene wrapper kept for Phaser compatibility) |
| pages/pageMap.as | src/scenes/LevelSelect.ts | DONE (full 1:1 port: pageMap extends BasePage; LevelSelect Phaser scene wrapper kept for Phaser compatibility; 3 levels/page, 4 pages, tekPage 0-3; level grid x=160+col*240, y=240; left/right arrows; back button; beforeShow() music-change logic only when prevPage==pTest; onClickLevel() checks unlock/full-version) |
| pages/pageTest.as | src/scenes/pageTest.ts | DONE (pageTest extends BasePage; lifecycle fully decoded: beforeShow sets currentMode=1, setResetState(true), bShowPressAnyKey logic, changeMusic(1); afterShow sets bStarted=false, setVisualLoading(false); afterHide calls machine.removeFromScene(); on_enterframe checks CommonStateHelper.isResetting; PageTestScene Phaser wrapper in same file) |
| pages/pageEdit.as | src/scenes/pageEdit.ts | DONE (pageEdit extends BasePage; lifecycle decoded: beforeShow copies saveCoinsData, updateHelpButton/Reset/Clear/OtherHints/AfterLogin/SoundButtons, changeMusic(0); afterShow: if selectedCarId==-1 processHelp() else loadCarOnStart(); afterHide: machine.removeFromScene() and MachineEditor.removeFromScene(); GarageScene Phaser wrapper in same file) |
| sounds/Sounds.as | src/audio/Sounds.ts | DONE (full 1:1 port verified: all volume constants match - 0.48/0.312/0.3/0.02/1.2/100/0.5/0.2/300; musicOn/soundsOn/engineOn flags; full method surface ported - playFlag/playClick/playRecord0/1/playDontHave/playBuy/playHook/playHit/playTimer/playPistol, beginEngine/endEngine/startEngine/stopEngine, playStolkShock/playStolk body-impact + player-hit logic, changeMusic/onStopMusic/getMusicVol/playMusic/onMusic/offMusic, onClickMusic/onClickSounds/onClickEngine toggles, setMainMenuButtons/setButtons; cue-based design returns SoundCue/EngineCue/MusicTransition for app audio layer) |
| sounds/EngineSound.as | src/audio/SoundManager.ts | DONE |
| pages/pageMultiplayer.as | src/scenes/pageMultiplayer.ts | DONE (pageMultiplayer extends BasePage; lifecycle: beforeShow calls gLayerManager.removeChilds, updateLang, setChildsMainMenu, setMainMenuButtons, changeMusic(0); mode/period combo arrays decoded; Multiplayer Phaser scene wrapper; network/server features stubbed) |
| pages/pageDevEdit.as | src/scenes/pageDevEdit.ts | DONE (pageDevEdit extends BasePage; lifecycle: beforeShow sets mode=RЕД., currentMode=1, layer.setEcr, wc.loadWorldFromXML, layer.setCoords, updateButtons; beforeHide saves camera coords, wc.saveWorldToXML; afterHide machine.removeFromScene + PlatEdit.removeFromScene; on_enterframe: edit mode updates camera/map, test mode calls updateDevResetState; DevEdit Phaser wrapper in same file) |

### CMain.ts mode constant correction (this session)
- `MODE_EDIT = 2` (was incorrectly 1 in previous version)
- `MODE_SANDBOX = 1` (was incorrectly 2 in previous version)
- AS3 confirmed: 0=game, 1=sandbox, 2=editor, 3=multiplayer

### Faithful UI rebuild (light "StyleManager.setStyle('light')" theme)
- MainMenu (src/scenes/MainMenu.ts): white 0xffffff sheet + 0xf0f0f0 20px graph grid;
  real wooden-beam "DREAM CAR RACING EVO" logo (extracted from SWF symbol1142 via FFDec,
  public/assets/sprites/logo.png) at (400,122). Fabricated dark theme/text-logo removed.
- Garage / car editor (src/scenes/Garage.ts): REDESIGNED from scratch to match pageEdit.as
  layout - graph-paper bg; top-left Help/Default Design/Clear Design (10,10/40/70 w90);
  top-right RACE button (790,10); left zoom/reset/turn toolbar (createLeftMenuButtons);
  car-price label (price_of_car {N} c.); three bottom windows (createDownWindows, h=242):
  left part-sliders 0..235, mid machine 235..585, right shop 585..800. Labels via
  Storage.getValue(). Removed the fabricated MY CARS list + SAVE/EXPORT/IMPORT/DELETE toolbar.
- CarBuilderUI (src/ui/CarBuilderUI.ts): re-styled to light theme - machine drawn as wooden
  beams (0xc79b5a fill / 0x6e4e23 outline) with steel bolts at joints and rubber tyres
  (tyre 0x1a1a1a + rim 0x9aa0a6 + spokes), instead of yellow dots. Debug HUD text hidden.
- Verified: `npm run build` clean; `npm run inspect` -> 0 errors, 0 missing assets.


### markGyperClusterRecurr(part, frameDots, solidClusters) - DFS
```
machine.sdots.setpar_dot("tb", false)
frameDots.setpar_dot("lastNumCluster", 0)
savedInd = clusterCount   // snapshot BEFORE incrementing
gc = gyperClusters[savedInd]
solidClusters[part.clusterNum].setTbGyper(gc, machine)
while markClustersOneIter(solidClusters, gc): {}
clusterCount++
for each flag1+isWheel part p:
    d0GInd = p.dot0.gyperClusterInd
    d1GInd = p.dot1.gyperClusterInd
    Case A: d0GInd==-1 AND d1GInd==savedInd:
        addGyperCluster(clusterCount, p.dot1); recurse(p); continue
    Case B: d0GInd==-1 AND d1GInd==-1: skip
    Case C (fall-through): d0GInd==savedInd:
        addGyperCluster(clusterCount, p.dot0); recurse(p)
```

### markClustersOneIter(solidClusters, gc): boolean
```
for i = 0..solidClusters.length-1:
    c = solidClusters[i]
    if not c.isTb: c.setTbDotsCountAndIncTb()
    if not c.isTb and c.tbDotCount > 0:
        if c.checkIfTbGyper(gc, machine): changed = true
return changed
```
- Single-pass iteration (confirmed from AS3 lines 1435-1597)
- Uses checkIfTbGyper (not checkIfTb) because this is the GYPER cluster variant

### getConnectedFrameCommonDots() (MGC instance method)
- IDENTICAL logic to MarkSolid.getConnectedFrameCommonDots (both use flag1+isBeamLike)
- AS3 lines 1603-1658 confirmed: uses §-___-_---_-_§ = isBeamLike
- In TypeScript port: delegates to static MarkSolid.getConnectedFrameCommonDots(this.machine)

### Critical corrections vs. prior session summaries
| Claim | Correct answer | Source |
|-------|---------------|--------|
| getConnectedFrameCommonDots uses isWheel | WRONG - uses isBeamLike | AS3 line 1634 |
| setTbDot in MGC sets lastNumCluster | WRONG - does NOT set it | AS3 lines 431-459 |
| MGC.mergeClusters reassigns isWheel parts | WRONG - reassigns isBeamLike parts | AS3 confirmed |

### Obfuscated name decoder (MGC-specific)
| Obfuscated | Decoded | Notes |
|---|---|---|
| §-_-_-_____§ | clusterCount | Running gyper cluster index (field + savedInd snapshot) |
| §-__--_-_--_§ | gyperClusters | GyperCluster[] array |
| §----__-__-_§ on GyperCluster | centerDot | RDot reference for recording position |
| §-__----_-__§ on GyperCluster | isRoot | Boolean: true for root-level clusters |

### SDots.setpar_dot (added for MGC/MarkSolid)
- Signature: `setpar_dot(name: string, val: unknown): void`
- Iterates dots[0..ndot] setting named property via double-cast: `(dot as unknown as Record<string, unknown>)[name] = val`
- Used for bulk-resetting dot fields: tb, lastNumCluster, isSign, gyperClusterInd

### PartDescription.ts aliases added (session 105-106)
| Getter/Setter | Stored as | Obfuscated |
|---|---|---|
| isBeamLike | isBuyable | §-___-_---_-_§ |
| isWheel | isSellable | §-_--§ |
| secondFlag | hasGas | §-_-__----___§ |

### Machine.ts method corrections (session 106)
- getThisDotFrameParts(dot): searches ALL parts with `flag1 && isBeamLike`; returns Part[]
- getThisDotStrongFrameParts(dot): searches ALL parts with `flag1 && isWheel`; returns Part[]
- Both return parts where dot0 or dot1 equals the given dot

---

## BasePage.as (pages/BasePage.as) - FULLY DECODED & PORTED

**Output:** dcr3-web/src/scenes/BasePage.ts
Abstract base class for all pages/scenes (MainMenu, Race, LevelSelect, LevelEditor).

### Instance fields
| Obfuscated | Decoded | Type | Default | Notes |
|---|---|---|---|---|
| §-___---_-_-§ | TWEEN_DURATION | Number (static const) | 0.3 | Fade-in/out duration in seconds |
| §--_-_-_--__§ | isInteractive | Boolean | false | Whether this page currently accepts mouse/key events |
| §--__--__-§ | hasOverlay | Boolean | false | Whether setStandartActions was called with overlay=true |
| §-_---_-_-§ | hasMouse | Boolean | true | Whether mouse listeners are registered |
| §-__---_§ | hasKeyboard | Boolean | true | Whether keyboard listeners are registered |
| §-__-_-__-___§ | hideTimeline | TimelineLite | null | Tween that animates the page OUT |
| §--_-___--_§ | showTimeline | TimelineLite | null | Tween that animates the page IN |
| §-__-_-_-_-_-§ | noMouseBounds | DisplayObject[] | [] | Bounds objects; mouse ignored inside any of these |
| §----______§ | menuManager | MenuManager | null | Back-reference to the MenuManager singleton |

### Lifecycle
- `beforeShow()` -> `startShow()` -> `afterShow()` -> [page active] -> `beforeHide()` -> `startHide()` -> `afterHide()`
- `setStandartActions(hasMouse, hasOverlay, hasKeyboard)` - creates show/hide tweens via menuManager.createFadeTween
- `on_mousedown` - sets CMain.mldown0 = true always; sets CMain.mldown1 = true only if !inNoMouseBounds()
- `inNoMouseBounds()` - returns true if mouse is inside ANY bounds rect in noMouseBounds[]
- `enableMenu()` / `disableMenu()` - activate/deactivate this page's interactive state
- `on_enterframe(event)` - override hook for per-frame game logic

---

## MenuManager.as (pages/MenuManager.as) - FULLY DECODED & PORTED

**Output:** dcr3-web/src/scenes/MenuManager.ts
Manages all page instances and their fade-transition lifecycle.

### Instance fields
| Obfuscated | Decoded | Type | Notes |
|---|---|---|---|
| §-_---_--_-§ | pMap | BasePage | pageMap (LevelSelect) |
| §-_--_----_-§ | pMain | BasePage | pageMainMenu |
| §--_-__--_-_§ | pMulti | BasePage | pageMultiplayer |
| §-_-_-_---__-§ | pTest | BasePage | pageTest (Race) |
| pEdit | pEdit | BasePage | pageEdit (garage + level editor) |
| §-__-__---_-§ | pDevEdit | BasePage | pageDevEdit |
| §-___-_-___-_§ | prevPage | BasePage | previously displayed page |
| §-___-_____-§ | currentPage | BasePage | currently on-screen page |
| §--__-----_§ | nextPage | BasePage | page we are transitioning TO |
| §--_---_--_§ | tmpPageNext | BasePage | next tmp page queued |
| §--_--__--_-§ | tmpPage | BasePage | currently shown tmp (modal) page |
| §-___-__-_---§ | tmpPageQueued | BasePage | tmp page queued during transition |
| §-______--§ | savedInteract | Boolean | saved isInteractive before tmp shown |
| §-_-_--_-_---§ | isTransitioning | Boolean | true during a page transition |
| §-_______---_§ | isTmpTransition | Boolean | true during a tmp-page transition |
| §-__--______-§ | container | Sprite | root page container |
| §-__-_--_--_§ | overlay | Sprite | overlay sprite (alpha animated) |
| §-_____--§ | loadingLabel | Label | "Loading..." label on overlay |
| §--_-_-__--§ | transCounter | int | internal counter incremented each hide |

### Transition state machine
- `changePage(page)` - transition to a new main page (hide current, then show new)
- `showTmpPage(page)` - show a modal page on top of currentPage
- `hideTmpPage()` - hide current tmp page and restore currentPage interactivity
- `replaceTmpPage(page)` - swap one tmp page for another
- `pageHideCompleted()` - callback from BasePage's hideTimeline; advances state machine
- `pageShowCompleted()` - callback from BasePage's showTimeline; advances state machine

---

## CommonStateHelper.as (pages/CommonStateHelper.as) - FULLY DECODED & PORTED

**Output:** dcr3-web/src/scenes/CommonStateHelper.ts
Static class - per-frame physics coordinator. ALL physics depends on this class.

### Static fields
| Obfuscated | Decoded | Type | Value | Notes |
|---|---|---|---|---|
| §-__--_--__§ | MODE_EDIT | String const | "РЕД." | Edit mode identifier |
| §-_-_______§ | MODE_TEST | String const | "ПРОВЕРКА" | Test/play mode identifier |
| §-_-_---__§ | MODE_RELEASE | String const | "РЕЛИЗ РЕД." | Default mode |
| §--___-_-__-§ | isResetting | Boolean | false | True during stabilization pass |
| §--_-__--_--§ | MAX_DIST | Number const | 8000 | World width sentinel (out-of-bounds threshold) |
| §-_--_-_-_-§ | abortPhysics | Boolean | false | Abort flag to break physics loop |
| §-___-_--_-__§ | isOutOfBounds | Boolean | false | True when car passed end of terrain |
| §-_-__-----_-§ | VIBR_STABLE_V1 | Number const | 3 | Vibration stability threshold |
| VIBR_UNSTABLE_V2 | VIBR_UNSTABLE_V2 | Number const | 9 | Vibration unstable threshold |
| §-_-____-_§ | unstable | Boolean | false | Set when wheel constraints diverge |
| §-_--_-___-_§ | rzem | RZem | null | Terrain reference |
| §---_-§ | bodyCon | DCon | null | machine.conStruct.bodyBl |
| §------_----§ | frameCon | DCon | null | machine.conStruct.mainBl |
| §--__--___--§ | wheelCon | DCon | null | machine.conStruct.wheelBl |
| §--__--_-__-§ | mconplList | MconplList | null | Platform spatial list |
| §-__-_-___-__§ | gConsList | GConsList | null | Ground constraint list |
| §-_-___-----§ | bridgesList | BridgesList | null | Dynamic bridge list |

### Machine field mappings (from Machine.ts field names)
| AS3 Obfuscated on machine | Decoded TS name | Notes |
|---|---|---|
| machine.§-__---__--§ | machine.wheelParts | WheelPart[] |
| machine.§-__-_-_--__§ | machine.shockParts | ShockPart[] |
| machine.§-___-----_-_§ | machine.airShockParts | AirShockPart[] |
| machine.§-__---____--§ | machine.angleShockParts | AngleShockPart[] |
| machine.§--__--___§ | machine.angleLockParts | AngleLockPart[] |
| machine.§----__--_§ | machine.reducerParts | ReducerPart[] |
| machine.§-____--_-_--§ | machine.spoilerParts | SpoilerPart[] |
| machine.§-__--__---§ | machine.turbineParts | TurbinePart[] |
| machine.§------_--_-§ | machine.shooting | reverse/special wheel accel mode |
| machine.§-___---_____§ | machine.flagA | gates spoiler force application |
| machine.§-----___-§ | machine.flipping | gates turbine force application |
| machine.§-----___-__§ | machine.hasTurbines | constraint tuning gate |
| machine.§-__--____§ | machine.speed | speed > 15 -> stiffer constraint |
| machine.§---__-_----§ | machine.stateCounter0 | nkon / collision accumulator |
| machine.§---_-_-----§ | machine.stateCounter1 | air frame counter |
| machine.§-__--__--_§ | machine.stateCounter2 | ground frame counter |
| machine.§---__-__-_§ | machine.angVelMag | average wheel engine force magnitude |
| machine.§-----_-_--_§ | machine.velocityVec | frame center velocity |
| machine.§-_-_-__-§ | machine.flagB | set to boosting || hopping in resetRotation |
| machine.§-___--__-_--§ | machine.boosting | boost key state |
| machine.§--_-_-_____§ | machine.hopping | hop key state |
| ManPart.§-_-_-_____--§ | manPart.hasBody | whether man has a body |
| ManPart.§-____-_---_§ | manPart.bodyBl | DCon for man body spring |
| ManPart.§-___-___-§ | manPart.centerDot | central body dot |

### Physics tick order (ph_resetMath)
1. `resetPlavnRS()` - advance spring/damper constraints (PBD position)
2. `resetVibr()` - vibration damping for wheels/shocks
3. `resetRotation()` - advance wheel rotation, brake/accelerate
4. `resetForces()` - spoiler/turbine aerodynamic forces
5. `resetStolk()` - collision resolution (terrain + platforms + bridges)
6. `resetKon()` - velocity constraint correction
7. `resetPrev()` - store AABB min/max for next frame

### ph_start stabilization
- Runs 300 iterations using ph_prevResetMathStable() before race begins
- If unstable flag trips, resets dot positions from SDots snapshot and retries
- setStartVelocity() assigns swirling pattern (i%4 -> NESW velocities at 0.75 px/step)

### checkMinMaxX logic
- Sets isOutOfBounds = true when maxx > (rzem.nzem - 1) * rzem.segmentWidth

---

## CMain.ts additions (this session)

| Field/getter | Type | Notes |
|---|---|---|
| `static get dt()` | Number | Alias for invFps (physics timestep). Machine.ts uses CMain.dt. |
| `isFullVersion` | Boolean | Replaces the AS3 `CMain.mochi.type == 1` (demoVersion) check. true = full version. |
| `menuManager` | IMenuManager | Back-reference used by pages. Replaces the wrong `pageEdit` and `preferences.theme` references. |

### CMain field fix history
- `CMain.preferences.theme === 1` in AS3 = `CMain.mochi.type == 1` = demo-mode check
  - Correct TypeScript: `!CMain.isFullVersion` (full version) or `CMain.isFullVersion` (demo check)
- `CMain.pageEdit.pEdit.showDontHave()` in AS3 = `CMain.menuManager.pEdit.showDontHave()`
  - Correct TypeScript: `(CMain.menuManager as any)?.pEdit?.showDontHave()`

### IMenuManager interface (expanded this session)
- Added: `pMap`, `pMain`, `pTest` properties and index signature `[key: string]: any`

---

## Visual Renderers (G*Part) - Port Status [COMPLETE]

All 13 part visual renderers in `decompiled/inner/scripts/§-_-----__§/G*Part.as` are
ported 1:1 to `dcr3-web/src/machine/parts/visual/` and wired into their Part class
via `initVisual(new G*Part(this) as any)` in the Part constructor. `npm run build`
passes clean. Each G*Part owns the part's SImage(s)/containers and implements
init/redraw/addToScene/removeFromScene/setVisible/draw(drawEdit|drawTest)/reDrawNewColor.

| AS3 source | TS file | Wired into | Status |
|---|---|---|---|
| GFramePart.as | visual/GFramePart.ts | FramePart.ts | 100% |
| GShockPart.as | visual/GShockPart.ts | ShockPart.ts | 100% |
| GAirShockPart.as | visual/GAirShockPart.ts | AirShockPart.ts | 100% |
| GAngleLockPart.as | visual/GAngleLockPart.ts | AngleLockPart.ts | 100% |
| GAngleShockPart.as | visual/GAngleShockPart.ts | AngleShockPart.ts | 100% |
| GReducerPart.as | visual/GReducerPart.ts | ReducerPart.ts | 100% |
| GPSPart.as | visual/GPSPart.ts | PSPart.ts | 100% |
| GEnginePart.as | visual/GEnginePart.ts | EnginePart.ts | 100% |
| GTurbinePart.as | visual/GTurbinePart.ts | TurbinePart.ts | 100% |
| GSpoilerPart.as | visual/GSpoilerPart.ts | SpoilerPart.ts | 100% |
| GTransPart.as | visual/GTransPart.ts | TransPart.ts | 100% |
| GWheelPart.as | visual/GWheelPart.ts | WheelPart.ts | 100% |
| GManPart.as | visual/GManPart.ts | ManPart.ts | 100% |

### Shared visual support stubs (backend wired during Phaser/asset integration)
- `visual/FlashStubs.ts` - FlashMatrix / FlashGraphics / FlashSprite (flash.geom.Matrix, flash.display.Sprite).
- `visual/MeshStubs.ts` - VertexData + TexTriangles (com.starling.utils.VertexData, §---_---_-_§.TexTriangles) for GWheelPart's deformable tyre fan mesh. Methods: setTexCoords/setColorAndAlpha/setPosition, uploadVertexData.
- `visual/HumanStubs.ts` - SpHuman (assets.swf symbol370 MovieClip: partHead/partBody/partArmUp/partArmDown/partLegUp/partLegDown + currentFrame/totalFrames/gotoAndStop), SpManAlloc0 (symbol404 Sprite), SSpriteContainer (starling SSprite). The rider pedalling keyframe transforms live in the SWF symbol timeline (graphical asset, not in AS3) and apply once the asset is wired.

### Key decoded names used by the wheel/man visuals
| Obfuscated | Owner | Decoded |
|---|---|---|
| §-_-_-__--_-§ | WheelPart | wheelDcon (DCon, deformable tyre ring) |
| §--__---_-__§ | WheelPart | nWheelDots |
| §-___-___-§ | Part | dot0 (hub/center dot) |
| §--_-__-_§ | DCon | baseDot (mesh center) |
| §-___---_-§ | SDots/SCon | dots array |
| §--_-__--_§ | SCon | beams (RBl array) |
| §-__-___-_---§ | DCon | platformCollisionCount (>0 => tyre deformed) |
| §--_-_-_-___§ | RBl | currentL (beam length) |
| §-_-_-_____--§ | ManPart | isBodyActive (ragdoll released) |
| §-____-_---_§ | ManPart | bodyDcon |
| §-__--____-_§ | ManPart | bodyDots |
| §-___-____-_§ | Machine | partsPictures |
| §-----___---§ | GMachine | pics (static PartsPictures) |
| §-___--__-_--§ | Machine | boosting |
| §--_-_-_____§ | Machine | hopping |

## Port Completion Audit (final pass)

Full-codebase audit reconciling 786 AS3 .as sources against the TypeScript port. Conclusion: all single-player game logic is ported; remaining un-ported AS3 falls into two intentional buckets.

### Corrected stale flags
- `sounds/Sounds.as` -> `src/audio/Sounds.ts`: previously mislabeled NOT PORTED. Verified as a complete 1:1 port (volume constants, music/sound/engine flags, all play* methods, engine start/stop, body-impact + player-hit collision logic, music change/fade, button toggles). Table entry corrected.

### Intentionally stubbed - server-dependent (no backend in web port)
Multiplayer/network UI is a structural 1:1 stub per pageMultiplayer.ts (lines 2-3): `Server-side network features ... are stubbed out in the web port as they require a backend not present here.` The following AS3 are deliberately NOT ported for that reason:
- UI/modal/multiplayer/EditLevelRestrictionsModalWindow.as
- RoomsList / RoomsListItem (room browser list)
- CreateRoomModallWindow / ProgressModallWindow
- Login / NewUser / Warning / BeforeSave network modals

### Intentionally replaced - third-party framework/library (web-native equivalents)
These AS3 packages are NOT 1:1 ported because Phaser/native-web replaces them:
- com/starling/* (Starling render framework) -> Phaser via ISImage/ISSprite abstractions
- com/greensock/* + TweenLite/TweenPlugin/VolumePlugin/PropTween/SimpleTimeline (GSAP) -> Phaser tweens / cue-based fades
- com/my_decoders/* + PNG chunk/filter/CRC32/byte-reader packages -> native browser image decoding
- JSONDecoder/Encoder/Tokenizer -> native JSON
- AGALMiniAssembler (Stage3D shader assembler) -> not needed under Phaser
- sequrity/* SiteLock-style security -> security/Exchange.ts stub

No further single-player game-logic ports are outstanding. Build (`npm run build` in dcr3-web) passes clean.

## Running & Debugging the Web Port

### How to run the game
- The playable game is the Vite app in `dcr3-web/`.
- Dev server (hot reload):  `cd dcr3-web; npm run dev`  -> open the printed localhost URL (default http://localhost:5173).
- Production preview:  `cd dcr3-web; npm run build` then `npm run preview` (serves the built `dist/` on http://localhost:4173).
- Entry point: `dcr3-web/index.html` -> `src/main.ts` -> Phaser `Boot` scene -> `MainMenu`. There is no separate "start" file to run; the game boots from the Vite app.

### Automated debug harness
- Command:  `cd dcr3-web; npm run debug`  (flags: `--no-build` to reuse the last build, `--headed` to watch the browser).
- Script: `dcr3-web/scripts/debug-run.mjs`. It builds, starts `vite preview`, launches headless Chromium (Playwright, WebGL via swiftshader), and:
  1. Loads the game and captures every console error/warning and page exception (treated as failures).
  2. Exercises every scene (MainMenu, LevelSelect, Garage, LevelEditor, Results, Race) for many frames.
  3. Simulates real gameplay in Race (holds accelerate + boost) and asserts the car advances a sane distance without the physics blowing up.
  4. Drives the genuine navigation loop with real pointer clicks (MainMenu -> LevelSelect -> Garage), proving button handlers do not throw.
  5. Writes one screenshot per scene to `scripts/screenshots/*.png` for visual review, plus `race-gameplay.png`.
- A green run prints `Errors: 0 | Warnings: 0` and exits 0.

### Visual inspection studio (player-like screenshot walkthrough)
- Command:  `cd dcr3-web; npm run inspect`  (flags: `--no-build` to reuse the last build, `--headed` to watch the browser).
- Script: `dcr3-web/scripts/inspect.mjs`. Where the debug harness proves the game does not throw, this tool exists to confirm every screen LOOKS right versus the original DCR Evo. It:
  1. Runs a STATIC asset audit first: scans `src/` for every referenced asset path (sprites/audio/levels) and reports which files are missing under `public/assets`.
  2. Boots the built game in Chromium and walks a scripted storyboard of every reachable state: MainMenu (+ Credits, Login, Progress, Sandbox, Multiplayer), LevelSelect, Garage (+ Test Drive, Export/Import Code, Save, second car), LevelEditor, Race (start, driving+boost, pause), and Results (success + failure).
  3. Per state, surfaces (does NOT suppress) console errors, uncaught exceptions and asset-not-found (the harness ignores these on purpose; the inspector does not, so missing art is found).
  4. Writes one numbered screenshot per state plus a contact-sheet `scripts/inspection/index.html` (open in a browser), `report.json` and `report.txt`.
- Output dir: `dcr3-web/scripts/inspection/`. A clean run prints `Errors: 0 | Runtime missing assets: 0 | Static missing: 0`.

### Fallback art generator
- Script: `dcr3-web/scripts/gen-fallback-art.mjs` (one-shot, run with `node`). Bakes the procedural fallback textures defined in `Boot.ts` (`logo`, `boost`) into real PNG files under `public/assets/sprites/` so they exist on disk (pixel-identical to the in-game fallback, rendered via the same Chromium canvas). Re-run it if those fallback drawings change.

### Bug fixed during inspection - Race pause teardown crash
- Symptom: rare (production/minified-build-only) `Cannot read properties of undefined (reading 'pause')` at `Race._togglePause` when leaving Race for Results.
- Cause: `this.physics.pause?.()` optional-chains the METHOD but not `this.physics`; a queued pause toggle (ESC / HUD button) can run after the scene's physics system is already torn down, so `this.physics` is undefined.
- Fix: optional-chain the system too - `this.physics?.pause?.()` / `this.physics?.resume?.()` in `Race.ts`. Pure lifecycle guard, no game-logic change. Verified by 6 consecutive clean `npm run inspect` runs (previously failed ~1 in 3).

## Physics fixes (gameplay stability) - this session

These reconcile the port's per-frame physics with the original `CommonStateHelper` / `CMain` pipeline. All are faithful to the AS3 unless noted.

- 14 substeps per frame: the original runs `ph_resetMath()` `CMain.§--______§ = 14` times per frame (CommonStateHelper.as:114-126). `PhysicsWorld` now advances at `PHYSICS_FPS * PHYSICS_SUBSTEPS` (30*14 = 420Hz) via a fixed-timestep accumulator, calling `DCon.step()` once per substep. `PHYSICS_SUBSTEPS = 14` is in `config/Constants.ts`.
- Terrain collision restored: `DCon.step()` ports the full `ph_resetMath` order including `resetStolk` -> `reset2KorrZem(zem, 0.25)` (terrain collision), which was previously missing entirely (the car free-fell). Damping passed to `reset3Kon` is the original 0.001 (speed<=15) / 0.0014 (speed>15).
- Per-substep input application: engine throttle, lean and boost are applied inside each substep (the original keeps input torque in the per-step accumulator that clears each substep). Throttle/lean/boost are each divided by `PHYSICS_SUBSTEPS` so the net per-frame force matches the original single-application tuning rather than being multiplied 14x.
- Start position past the border zone: terrain collision in `reset2KorrZem` only acts on cells `[borderCells, nzem-1-borderCells]` (borderCells = 86). The car now spawns at `zem.borderX + xstep*4` (just inside the collidable region) instead of x=300, which sat in the non-collidable border zone and let the car fall through. Procedural terrain (`LevelGenerator.generateTerrain`) flattens its safe-start window at `borderCells` instead of cells 0..60. Race HUD distance is measured relative to the start X.
- Instability safety valve (faithful): `DCon.unstable` maps to `CommonStateHelper.§-_--_-_-_-§`. The `reset3Kon` force-delta spike check sets it; `PhysicsWorld.update` clears it each frame and aborts the remaining substeps when set (CommonStateHelper.as:118-120), so a transient diverging constraint cannot integrate into an exploded position.
- Per-substep velocity clamp (port-only stability guard, NOT in AS3): `DCon.MAX_DOT_SPEED = 25` px/substep clamps each dot's speed in `reset3Kon` / `reset3KonWheels`. The port's `Machine` is an approximation of the faithful `WheelPart`; on a hard, deeply-penetrating landing it can inject an explosive velocity that makes the v^2 aerodynamic drag diverge the next substep. The clamp sits far above any legitimate driving speed (normal play is a few px/substep; terrain cell width is 28px) so it has no effect on real play, only on runaway divergence.
- Camera divergence guard: `Race.update` holds the last good camera position when the machine center is non-finite and clamps `camY` to a sane band, so no physics transient can blank the viewport.

## Constant-fidelity audit + physics stress tests - this session

Exhaustive numeric-constant comparison of the ported physics/world files against the AS3 sources, plus a deterministic physics stress-test suite. Core integration constants (DT=1/30, gravity=0.004, RDot m/ks/ktr, RBl f/fs/fr/kfs/kfr/ktr, instability thresholds 9 / 8000 / 10 / 1.1, friction shares 0.5 / 0.25, stolk 1.2 / 5, velocity smoothing 0.02) were verified to match the AS3 exactly.

### Constant mismatches found and corrected (1:1 with AS3)
- `World.setBridge` (`src/constr/World.ts`): the bridge-beam setup set the WRONG `RBl` fields. AS3 `World.as:340-347` sets `springType` (`§----____-_-§`) = 1 and `kvibr` (`§-_____--_-_-§`) = 10 (and `f = 85`). The port was instead setting `ktr = 1`, `fs = 10`, `fr = 10`. Corrected to `springType = SPRING_ONE_SIDED`, `f = 85`, `kvibr = 10`; `ktr`/`fs`/`fr` now keep their RBl defaults (0.35 / 1 / 1) exactly as in AS3. Field identities cross-checked against the RBl decoder table above and RBl.as:74 / 44 / 346 (`@kvibr`).
- `RBl.ts` static sentinel `CONST_1B`: was `1`, corrected to `0.35` to match AS3 `RBl.as:10` (`§--_-____-§ = 0.35`). Unused at runtime; fixed for value fidelity only.

### Port-only additions confirmed (intentional, not AS3 regressions)
`DCon.MAX_DOT_SPEED = 25` / `MAX_DOT_SPEED2 = 625` and `DCon.g = 0.004` (mirrored from World gravity) are deliberate port stability/convenience additions, documented inline in `DCon.ts`.

### Physics stress-test suite
- Command: `cd dcr3-web; npm run test:physics` (runs `tests/physics-stress.ts` via `tsx`, no browser needed; the physics modules are Phaser-free).
- Constructs bodies directly from `DCon`/`RDot`/`RBl` plus a minimal flat `RZem` fixture (only the fields `reset2KorrZem` reads: `rdl_x`, `xstep`, `ys`, `nzem`, `borderCells`, `x0`, `ktr`).
- Six scenarios, 26 assertions: core-constant checks, free fall under gravity, a rigid quad dropped on flat ground (settles, stays rigid), an over-stretched spring relaxing, an extreme injected velocity contained by the `MAX_DOT_SPEED` clamp, and a high-speed terrain slam (transient squish that recovers to near-rigid). Every scenario asserts: no NaN/Infinity in any dot x/y/vx/vy/dx/dy, per-substep speed stays within the clamp, beams never blow up, and the body stays within sane world bounds. All 26 pass.

### Outstanding asset/feature gaps surfaced by the coverage audit (NOT physics/constants; left for user triage)
Verified-absent or possibly-unwired (not addressed this pass to avoid blind changes): empty `public/assets/fonts/` (RKFlow TTFs not deployed), non-engine SFX defined in `Sounds.ts` not loaded by `Preloader`/`SoundManager`, the three Save modal dialogs (SaveCar/SaveDesign/SaveLevel), and grass/terrain decoration meshes (stubs only). The single-machine atlas (`machine_tex.png`) path in the legacy `GMachine.createAtlas` route is unused - car parts render from the individual part PNGs (`wheel_*.png`, `engine_*.png`, ... all present) via the ported `G*Part` renderers.

### Machine render backend wired to Phaser (Starling-compat) - 1:1 port progress
- `Part.getRegionName()` (`src/machine/parts/Part.ts`) was a stub returning `''`; now ported 1:1 from AS3 `Part.as:3621`. Decoded the obfuscated control flow:
  - custom part (`isRedraw()`): `"custom_" + spriteName + (ownerTag - OPPONENT_LIMIT)`
  - skinned default (`ownerTag != -1`): `getDefcRegionName(getSkinCode(type, ownerTag), type)` => `"defc_{skin}_{sprite}"`
  - plain default: `"def_" + spriteName + getVisualUpgradeLevel()`
  Verified every produced name exists in `public/assets/machine/machine_tex.xml` (e.g. `def_wheel1..16`, `def_engine1..16`, `def_frame1..4`, `defc_*`, `custom_*`).
- `OPPONENT_LIMIT` was a `?? 0` globalThis fallback in `Part.ts`; corrected to the real AS3 value `PartsPictures.nextTag` (= 1000, `PartsPictures.as:25 §-__--_-_-__-§ = 1000`). `isThisTagOpponents`/`isThisPartCustom` now use it directly.
- `GMachine` render-factory stubs that threw "not yet wired to Phaser" are now wired to the new Phaser Starling-compat backend (`src/render/PhaserStarling.ts`): `createRenderTexture` -> `PhaserRenderTexture`, `buildTextureAtlasFromXml` -> `buildAtlas`, `createSImageFromTexture`/`createSSprite`/`createEraseImage` -> PhaserStarling factories, `createPartsPictures` -> `PartsPictures.loadDefault()` + `new PartsPictures()`.
- `GMachine.createRegionImage` now reads pivot gaps via the static `PartsPictures.getBmdGaps(type)` (AS3 `PartsPictures.as:3088` is `public static`), matching the original; the prior code wrongly called it on the `pics` instance.
- Added `PhaserRenderTexture` (writable 2048x2048 atlas surface seeded from `machine_tex.png`) to `PhaserStarling.ts`.
- Build green (`npm run build`). REMAINING for visible car: CMain runtime hooks (`scene.machineContainer`, `machineAtlasXmlBytes`, `machinePNG`, `scaleContainer`), Preloader atlas load (`machine_tex` png+xml), and Garage GMachineEditor integration.
