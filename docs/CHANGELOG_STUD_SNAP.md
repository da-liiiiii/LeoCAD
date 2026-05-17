# 零件 Stud 吸附功能 — 修改日志

## 修改概述

为普通零件（非火车轨道）在插入/移动时实现基于 stud 格点的精确吸附，替代原来仅基于包围盒面的粗粒度定位。

---

## 修改记录

### 2026-05-10 — 第一版：Stud 格点吸附

**修改文件**：`common/lc_view.cpp`，第 518-577 行

**函数**：`lcView::GetMouseInsertPieceInfo()` 中射线命中已有零件后的定位分支

**问题**：
- `PieceInfoRayTest.Plane` 来自 `lcBoundingBoxRayIntersectDistance`，只有一个非零分量（如 `(0, 0, 24)`），切线轴信息被丢弃
- 新零件始终定位到被击中零件的局部坐标原点，无法随光标移动到不同 stud

---

#### 代码变更

**原代码**（第 518-541 行）：

```cpp
lcVector3 Position = ObjectRayTest.PieceInfoRayTest.Plane;

if (Position.x > 0.0f)
    Position.x += fabsf(Info->GetBoundingBox().Min.x);
else if (Position.x < 0.0f)
    Position.x -= fabsf(Info->GetBoundingBox().Max.x);
else if (Position.y > 0.0f)
    Position.y += fabsf(Info->GetBoundingBox().Min.y);
else if (Position.y < 0.0f)
    Position.y -= fabsf(Info->GetBoundingBox().Max.y);
else if (Position.z > 0.0f)
    Position.z += fabsf(Info->GetBoundingBox().Min.z);
else if (Position.z < 0.0f)
    Position.z -= fabsf(Info->GetBoundingBox().Max.z);

if (gMainWindow->GetRelativeTransform())
    Position = lcMul31(ActiveModel->SnapPosition(Position), ObjectRayTest.PieceInfoRayTest.Transform);
else
    Position = ActiveModel->SnapPosition(lcMul31(Position, ObjectRayTest.PieceInfoRayTest.Transform));

lcMatrix44 WorldMatrix = ObjectRayTest.PieceInfoRayTest.Transform;
WorldMatrix.SetTranslation(Position);

return { { lcInsertPieceInfo{ Info, WorldMatrix, gMainWindow->mColorIndex } }, false };
```

**新代码**（第 518-577 行）：

```cpp
// Plane from bounding box intersection - only one component is non-zero, indicating which face was hit.
const lcVector3& Plane = ObjectRayTest.PieceInfoRayTest.Plane;

// Compute the exact hit point in the hit piece's local space using the ray parameters.
const lcMatrix44 InverseTransform = lcMatrix44AffineInverse(ObjectRayTest.PieceInfoRayTest.Transform);
const lcVector3 LocalStart = lcMul31(ObjectRayTest.Start, InverseTransform);
const lcVector3 LocalEnd = lcMul31(ObjectRayTest.End, InverseTransform);
const lcVector3 LocalDir = lcNormalize(LocalEnd - LocalStart);
const lcVector3 LocalHitPoint = LocalStart + LocalDir * ObjectRayTest.Distance;

// Snap a coordinate to the nearest stud position on the hit piece.
// Stud count is derived from the hit piece's bounding box size.
auto SnapToStud = [](float value, float bboxSize)
{
    const float studSpacing = 20.0f;
    const int studCount = (int)roundf(bboxSize / studSpacing);
    const float firstStud = -(studCount - 1) * 0.5f * studSpacing;
    const float lastStud = firstStud + (studCount - 1) * studSpacing;
    float result = firstStud + roundf((value - firstStud) / studSpacing) * studSpacing;
    if (result < firstStud) result = firstStud;
    if (result > lastStud) result = lastStud;
    return result;
};

const lcBoundingBox& HitBBox = MousePiece->mPieceInfo->GetBoundingBox();
lcVector3 Position;

if (Plane.x > 0.0f || Plane.x < 0.0f)
{
    Position.y = SnapToStud(LocalHitPoint.y, HitBBox.Max.y - HitBBox.Min.y);
    Position.z = SnapToStud(LocalHitPoint.z, HitBBox.Max.z - HitBBox.Min.z);
    Position.x = Plane.x + (Plane.x > 0.0f ? fabsf(Info->GetBoundingBox().Min.x) : -fabsf(Info->GetBoundingBox().Max.x));
}
else if (Plane.y > 0.0f || Plane.y < 0.0f)
{
    Position.x = SnapToStud(LocalHitPoint.x, HitBBox.Max.x - HitBBox.Min.x);
    Position.z = SnapToStud(LocalHitPoint.z, HitBBox.Max.z - HitBBox.Min.z);
    Position.y = Plane.y + (Plane.y > 0.0f ? fabsf(Info->GetBoundingBox().Min.y) : -fabsf(Info->GetBoundingBox().Max.y));
}
else if (Plane.z > 0.0f || Plane.z < 0.0f)
{
    Position.x = SnapToStud(LocalHitPoint.x, HitBBox.Max.x - HitBBox.Min.x);
    Position.y = SnapToStud(LocalHitPoint.y, HitBBox.Max.y - HitBBox.Min.y);
    Position.z = Plane.z + (Plane.z > 0.0f ? fabsf(Info->GetBoundingBox().Min.z) : -fabsf(Info->GetBoundingBox().Max.z));
}
else
{
    Position = Plane;
}

if (gMainWindow->GetRelativeTransform())
    Position = lcMul31(ActiveModel->SnapPosition(Position), ObjectRayTest.PieceInfoRayTest.Transform);
else
    Position = ActiveModel->SnapPosition(lcMul31(Position, ObjectRayTest.PieceInfoRayTest.Transform));

lcMatrix44 WorldMatrix = ObjectRayTest.PieceInfoRayTest.Transform;
WorldMatrix.SetTranslation(Position);

return { { lcInsertPieceInfo{ Info, WorldMatrix, gMainWindow->mColorIndex } }, false };
```

---

#### 变更要点

| # | 变更 | 说明 |
|---|---|---|
| 1 | `LocalHitPoint` 反算 | `InverseTransform` → 世界射线转局部 → `Start + Dir * Distance` = 精确三角面命中点 |
| 2 | `SnapToStud(value, bboxSize)` | `bboxSize / 20` = stud 数量 → `firstStud = -(count-1)*10` → 取整吸附 → 钳制边界 |
| 3 | `HitBBox = MousePiece->mPieceInfo->GetBoundingBox()` | 从被击中零件拿包围盒，用于计算其 stud 布局 |
| 4 | 切线轴吸附 / 法线轴偏移 | Plane 识别命中面 → 切线轴调用 SnapToStud，法线轴用包围盒偏移贴紧表面 |

---

#### SnapToStud 算法详解

```
studCount = round(bboxSize / 20)
firstStud = -(studCount - 1) * 10
 →
 1x1  (bboxSize=20): count=1, first=0     → stud 在 [0]
 2x4  (bboxSize=40): count=2, first=-10   → stud 在 [-10, 10]
 3x5  (bboxSize=60): count=3, first=-20   → stud 在 [-20, 0, 20]
 4xn  (bboxSize=80): count=4, first=-30   → stud 在 [-30, -10, 10, 30]
```

---

**局限**：
- 依赖包围盒尺寸估算 stud 数量和位置，对异形零件（楔形板、跳线板等）可能不准确
- 仅在插入/移动零件且有命中目标时生效
- 侧面的 SNOT（Studs Not On Top）零件未特殊处理

**后续计划**：
- 为常见零件建立显式 stud 连接点数据库（类似 `traintrack.json`）
- 处理移动已有零件时的 stud 吸附
- 支持 anti-stud（底面孔）匹配

---

### 2026-05-10 — 第二版：竖直 Z 方向射线

**问题**：屏幕光标射线可能打到零件侧面（光滑无 stud），导致不该吸附时也吸附；且侧面命中面的判断依赖包围盒面信息，对旋转零件不准确。

**方案**：抛弃屏幕光标方向射线，改用**竖直 Z 方向射线**——从鼠标投影的 XY 位置，沿世界 -Z 方向垂直向下发出射线。模拟"从上方放砖"的物理直觉，天然只命中零件顶面或底面。

**改动范围**：`common/lc_view.cpp`，函数 `GetMouseInsertPieceInfo` 整体重构（第 493-617 行）

**新增代码**（射线生成逻辑，第 497-545 行）：

```cpp
// 1. 鼠标反投影 → 世界空间射线
std::array<lcVector3, 2> ClickPoints = {{ lcVector3((float)mMouseX, (float)mMouseY, 0.0f), lcVector3((float)mMouseX, (float)mMouseY, 1.0f) }};
UnprojectPoints(ClickPoints.data(), 2);

// 2. 确定参考水平面 Z 高度（模型中心，无零件则 Z=0）
lcVector3 ReferencePos;
if (!ActiveModel->GetFocusPosition(ReferencePos))
{
    lcVector3 Min, Max;
    if (ActiveModel->GetVisiblePiecesBoundingBox(Min, Max))
        ReferencePos = (Min + Max) * 0.5f;
    else
        ReferencePos = lcVector3(0.0f, 0.0f, 0.0f);
}

// 3. 鼠标射线与水平面相交 → 得到世界 XY
const lcVector3 MouseDir = ClickPoints[1] - ClickPoints[0];
lcVector3 WorldXY;
if (fabsf(MouseDir[2]) > 0.0001f)
{
    const float t = (ReferencePos[2] - ClickPoints[0][2]) / MouseDir[2];
    WorldXY = ClickPoints[0] + MouseDir * t;
}
else
{
    WorldXY = ReferencePos;
}

// 4. 构造竖直 Z 方向射线（从高处 → 低处）
const float RayExtent = 100000.0f;
const lcVector3 RayStart(WorldXY[0], WorldXY[1], ReferencePos[2] + RayExtent);
const lcVector3 RayEnd(WorldXY[0], WorldXY[1], ReferencePos[2] - RayExtent);

lcObjectRayTest ObjectRayTest;
ObjectRayTest.PiecesOnly = true;
ObjectRayTest.IgnoreSelected = IgnoreSelected;
ObjectRayTest.ViewCamera = mCamera;
ObjectRayTest.Start = RayStart;
ObjectRayTest.End = RayEnd;

ActiveModel->RayTest(ObjectRayTest);
```

**流程对比**：

```
之前：屏幕光标 → 射线 (任意方向) → 可能命中侧面 → stud 吸附 (侧面不该吸附)
之后：屏幕光标 → 投影XY → 竖直 Z↓ 射线 → 只命中顶面/下面 → stud 吸附 (天然正确)
```

**移除的调用**：`lcView::RayTest(true, IgnoreSelected)` — 不再使用屏幕光标方向射线

---

### 2026-05-10 — 第三版：多射线（移动零件底面全覆盖）

**问题**：大零件放小零件上（如 2x3 砖放在 1x1 底座），单根中心射线可能完全错过底座，导致：
- 零件"掉回"网格平面
- 只能以 1 种方式拼搭，无法利用零件底部多个 stud 位置

**方案**：从移动零件包围盒底面角 `(Min.x, Min.y)` 开始，以 20 LDU（一个 stud 单位）为步长遍历整个底面，每个格点发一根竖直 Z↓ 射线。取所有命中中世界 Z 最高者。

**修改代码**（`common/lc_view.cpp`，第 533-582 行）：

```cpp
// Cast vertical Z-down rays from each stud position on the moving piece's bottom face.
// Rays start from the bounding box corner (Min.x, Min.y) and step by one stud unit (20 LDU).
// Among all hits, keep the one with the highest world-space Z (topmost surface).
const lcBoundingBox& InfoBBox = Info->GetBoundingBox();
const float RayExtent = 100000.0f;

lcObjectRayTest BestRayTest;
float BestHitZ = -FLT_MAX;
int TotalRays = 0;

for (float lx = InfoBBox.Min.x; lx <= InfoBBox.Max.x + 0.01f; lx += 20.0f)
{
    for (float ly = InfoBBox.Min.y; ly <= InfoBBox.Max.y + 0.01f; ly += 20.0f)
    {
        const lcVector3 RayStart(WorldXY[0] + lx, WorldXY[1] + ly, ReferencePos[2] + RayExtent);
        const lcVector3 RayEnd(WorldXY[0] + lx, WorldXY[1] + ly, ReferencePos[2] - RayExtent);

        lcObjectRayTest ObjectRayTest;
        ObjectRayTest.PiecesOnly = true;
        ObjectRayTest.IgnoreSelected = IgnoreSelected;
        ObjectRayTest.ViewCamera = mCamera;
        ObjectRayTest.Start = RayStart;
        ObjectRayTest.End = RayEnd;

        ActiveModel->RayTest(ObjectRayTest);
        TotalRays++;

        if (ObjectRayTest.ObjectSection.Object)
        {
            const lcVector3 HitWorld = ObjectRayTest.Start + lcNormalize(ObjectRayTest.End - ObjectRayTest.Start) * ObjectRayTest.Distance;
            if (HitWorld[2] > BestHitZ)
            {
                BestHitZ = HitWorld[2];
                BestRayTest = ObjectRayTest;
            }
        }
    }
}

lcObjectRayTest& ObjectRayTest = BestRayTest;
```

**变更要点**：

| # | 变更 | 说明 |
|---|---|---|
| 1 | `for (lx = Min.x; lx <= Max.x; lx += 20)` | 从包围盒最小角开始，一个 stud 单位步进 |
| 2 | 世界空间命中 Z 比较 | `HitWorld[2] > BestHitZ` 取最高命中面 |
| 3 | `BestRayTest` 保存最佳射线结果 | 后续 stud 吸附/轨道连接逻辑不变 |
| 4 | `TotalRays` 计数器 | 调试输出射线总数 |

**射线数量示例**：
```
1x1 (bbox 20x20): 2×2 = 4 根
2x3 (bbox 40x60): 3×4 = 12 根
2x4 (bbox 40x80): 3×5 = 15 根
```

**效果**：大零件放小底座时，即使中心射线错过，边缘射线仍能命中底座。取最高命中面 Z 确定放置高度。

---

### 2026-05-10 — 第四版：简化 Z-only，移除 XY stud 吸附

**问题**：第三版保留了复杂的 XY stud 吸附逻辑（`SnapToStud`、`LocalHitPoint` 反算、面判定），但零件的 XY 方向被吸附到某个固定点，无法随光标自由移动。

**方案**：水平坐标保持鼠标投影的 `WorldXY` 不变，仅用多射线检测最高表面 Z 来确定放置高度。

**修改代码**（`common/lc_view.cpp`，第 601-615 行）：

```cpp
// Z-only: keep XY from mouse projection, use highest detected Z as placement height.
lcVector3 Position(WorldXY[0], WorldXY[1], BestHitZ - InfoBBox.Min.z);

if (gMainWindow->GetRelativeTransform())
    Position = lcMul31(ActiveModel->SnapPosition(Position), ObjectRayTest.PieceInfoRayTest.Transform);
else
    Position = ActiveModel->SnapPosition(lcMul31(Position, ObjectRayTest.PieceInfoRayTest.Transform));

qDebug() << "[StudSnap] BestHitZ:" << BestHitZ
         << "| FinalPos:" << Position[0] << Position[1] << Position[2];

lcMatrix44 WorldMatrix = ObjectRayTest.PieceInfoRayTest.Transform;
WorldMatrix.SetTranslation(Position);

return { { lcInsertPieceInfo{ Info, WorldMatrix, gMainWindow->mColorIndex } }, false };
```

**移除的代码**：
- `Plane` 面判定 + if/else 分支（~50 行）
- `SnapToStud` lambda
- `InverseTransform` / `LocalHitPoint` 反算
- `HitBBox` 查询

**效果**：
- 水平位置由鼠标自由控制，不做 stud 格点吸附
- 高度由多射线检测到的最高面自动确定
- 代码量减少约 60 行

---

### 2026-05-10 — 第五版：修复坐标空间混淆 Bug

**问题**：第四版中 `Position` 使用世界空间坐标（`WorldXY` + `BestHitZ`），但后续仍沿用了旧代码的 `lcMul31(Position, Transform)` 将基座零件 Transform 再次叠加到 Position 上。这在基座零件不在原点或有旋转时导致位置完全错误。

**分析**：
- 旧代码：`Position` 来自 `Plane`（命中零件**局部空间**坐标）→ `lcMul31` 正确地将局部转世界
- 新代码：`Position` 已是**世界空间**坐标 → `lcMul31` 错误地叠加了基座零件偏移

**修改**（第 601-610 行）：

移除前：
```cpp
lcVector3 Position(WorldXY[0], WorldXY[1], BestHitZ - InfoBBox.Min.z);

if (gMainWindow->GetRelativeTransform())
    Position = lcMul31(ActiveModel->SnapPosition(Position), ObjectRayTest.PieceInfoRayTest.Transform);
else
    Position = ActiveModel->SnapPosition(lcMul31(Position, ObjectRayTest.PieceInfoRayTest.Transform));

lcMatrix44 WorldMatrix = ObjectRayTest.PieceInfoRayTest.Transform;
WorldMatrix.SetTranslation(Position);
```

修复后：
```cpp
lcVector3 Position(WorldXY[0], WorldXY[1], BestHitZ - InfoBBox.Min.z);
Position = ActiveModel->SnapPosition(Position);

lcMatrix44 WorldMatrix = lcMatrix44Translation(Position);
```

**变更要点**：
- 移除 `lcMul31(Position, Transform)` — Position 已在世界空间，无需再转换
- 移除 `GetRelativeTransform()` 分支
- `lcMatrix44Translation(Position)` 替代继承基座零件 Transform — 新零件使用单位旋转

---

### 2026-05-10 — 第六版：局部 stud 偏移应用旋转矩阵

**问题**：多射线的局部偏移 `(lx, ly)` 直接叠加到世界 `WorldXY`，未考虑零件旋转。当零件绕 Z 旋转 90° 后，局部 (lx=-20, ly=0) 在世界空间的实际位置应在不同方向，而非始终沿 X 偏移。结果：射线位置与旋转后的零件底面完全不重合。

**修改**（第 540-560 行）：

新增旋转矩阵提取（循环前）：
```cpp
// 提取移动零件的旋转矩阵，用于将局部 stud 偏移转换到世界空间。
lcMatrix33 PieceRotation;
if (MovingPiece)
    PieceRotation = lcMatrix33(MovingPiece->mModelWorld);
else
    PieceRotation = lcMatrix33Identity();
```

循环内偏移旋转：
```cpp
// 之前：
const lcVector3 RayStart(WorldXY[0] + lx, WorldXY[1] + ly, ...);

// 之后：
const lcVector3 LocalOffset(lx, ly, 0.0f);
const lcVector3 WorldOffset = lcMul(LocalOffset, PieceRotation);
const lcVector3 RayStart(WorldXY[0] + WorldOffset[0], WorldXY[1] + WorldOffset[1], ...);
```

**变更要点**：

| # | 变更 | 说明 |
|---|---|---|
| 1 | `lcMatrix33(MovingPiece->mModelWorld)` | 从移动零件世界矩阵提取 3x3 旋转部分 |
| 2 | `lcMul(LocalOffset, PieceRotation)` | 局部偏移先旋转再叠加，射线与零件实际方位对齐 |
| 3 | `MovingPiece == nullptr` 时用 `lcMatrix33Identity()` | 新插入零件无旋转，行为不变 |

---

### 2026-05-10 — 第七版：Stud 格点中心发光线 + 边缘内缩

**问题**：之前的射线从包围盒边缘 `(Min.x, Min.y)` 开始以 20 LDU 步进。对于 1x1 零件，射线落在角上 `(-10, -10)` 而非中心，全部 miss。且两个零件紧靠时，边缘射线可能误命中旁边零件顶面。

**方案**：
1. 按 stud 格点发光线：`FirstStudX = -(StudCountX / 2.0) * 20.0f`，迭代 `ix <= StudCountX`
2. 边缘内缩 1 LDU：最外圈光线向中心缩进，避免紧靠时误判叠放

**修改代码**（`common/lc_view.cpp`，第 547-601 行）：

```cpp
// 按 stud 格点中心发射光线（非包围盒边缘）。
const int StudCountX = (int)roundf((InfoBBox.Max.x - InfoBBox.Min.x) / 20.0f);
const int StudCountY = (int)roundf((InfoBBox.Max.y - InfoBBox.Min.y) / 20.0f);
qDebug() << "StudCountX:" << StudCountX
         << "StudCountY:" << StudCountY;
const float FirstStudX = -(StudCountX / 2.0) * 20.0f;
const float FirstStudY = -(StudCountY / 2.0) * 20.0f;
qDebug() << "FirstStudX:" << FirstStudX
         << "FirstStudY:" << FirstStudY;
const float EdgeInset = 1.0f; // 边缘光线向中心缩进，避免紧靠时误判叠放

for (int ix = 0; ix <= StudCountX; ix++)
{
    float lx = FirstStudX + ix * 20.0f;

    if (ix == 0) lx += EdgeInset;
    else if (ix == StudCountX) lx -= EdgeInset;

    for (int iy = 0; iy <= StudCountY; iy++)
    {
        float ly = FirstStudY + iy * 20.0f;

        if (iy == 0) ly += EdgeInset;
        else if (iy == StudCountY) ly -= EdgeInset;

        const lcVector3 LocalOffset(lx, ly, 0.0f);
        const lcVector3 WorldOffset = lcMul(LocalOffset, PieceRotation);
        const lcVector3 RayStart(WorldXY[0] + WorldOffset[0], WorldXY[1] + WorldOffset[1], ReferencePos[2] + RayExtent);
        const lcVector3 RayEnd(WorldXY[0] + WorldOffset[0], WorldXY[1] + WorldOffset[1], ReferencePos[2] - RayExtent);
        // ... RayTest and BestHitZ tracking
    }
}
```

**变更要点**：

| # | 变更 | 说明 |
|---|---|---|
| 1 | `FirstStudX = -(StudCountX / 2.0) * 20.0f` | 浮点除法，stud 格点对称分布 |
| 2 | `ix <= StudCountX` | 比 stud 数量多一根射线，覆盖两端边界 |
| 3 | 边缘内缩 `EdgeInset = 1.0f` | 最外圈光线向中心缩 1 LDU，避免误命中邻件 |
| 4 | 删除旧包围盒边缘循环体 | 移除了 `for (float ly = InfoBBox.Min.y; ...)` 旧循环 |

**射线数量**：
```
1x1 (bbox 20x20): 2×2 = 4 根
2x3 (bbox 40x60): 3×4 = 12 根
2x4 (bbox 40x80): 3×5 = 15 根
```

---

### 2026-05-15 — 第八版：WorldXY 改用相机方向射线 + 相机平面后备

**问题 1**：WorldXY 通过鼠标射线与固定水平面 `Z = ReferencePos[2]` 求交。视角与网格面夹角太小（相机接近水平）时，`MouseDir[2]` 极小导致 t 值爆炸。实测轻微移动光标，WorldXY 从 `(94, 2)` 跳到 `(26, 19)`。

**问题 2**：更换为相机朝向平面后，Insert 时所有新增零件只会叠放在第一个零件上方。原因：`RayTest` 相机射线总是命中离相机最近的零件（大底座），导致 WorldXY 被固定在该零件表面。

**方案**：
1. 主路径：`lcView::RayTest(true, IgnoreSelected)` — 屏幕光标射线直接命中三角面，XY 取自真实世界空间命中点
2. 后备路径（未命中时）：相机朝向平面求交 — 光标位置跟随，在浅视角下也稳定
3. 最后保底：`ReferencePos`（模型中心）

**修改代码**（`common/lc_view.cpp`，第 595-617 行）：

移除前（固定水平面求交）：
```cpp
const lcVector3 MouseDir = ClickPoints[1] - ClickPoints[0];
lcVector3 WorldXY;
if (fabsf(MouseDir[2]) > 0.0001f)
{
    const float t = (ReferencePos[2] - ClickPoints[0][2]) / MouseDir[2];
    WorldXY = ClickPoints[0] + MouseDir * t;
}
else
    WorldXY = ReferencePos;
```

修复后（相机射线 + 相机平面后备）：
```cpp
lcObjectRayTest WorldRayTest = RayTest(true, IgnoreSelected);
lcVector3 WorldXY;
if (WorldRayTest.ObjectSection.Object)
    WorldXY = WorldRayTest.Start + lcNormalize(WorldRayTest.End - WorldRayTest.Start) * WorldRayTest.Distance;
else
{
    const lcVector3 CameraDir = lcNormalize(mCamera->mTargetPosition - mCamera->mPosition);
    const lcVector4 CameraPlane(CameraDir, -lcDot(CameraDir, ReferencePos));
    if (!lcLineSegmentPlaneIntersection(&WorldXY, ClickPoints[0], ClickPoints[1], CameraPlane))
        WorldXY = ReferencePos;
}
WorldXY = ActiveModel->SnapPosition(WorldXY);
```

**变更要点**：

| # | 变更 | 说明 |
|---|---|---|
| 1 | `RayTest(true, IgnoreSelected)` 取 XY | 屏幕光标射线命中真实三角面，XY 精准反映光标位置 |
| 2 | 相机朝向平面后备 | 未命中时相机平面求交，所有视角稳定，跟随光标 |
| 3 | `SnapPosition(WorldXY)` | Z↓ 射线前对 XY 做格点吸附，射线从格点位置下探更精准 |
| 4 | 移除固定水平面 `t = (RefZ - ClickZ) / MouseDir[2]` | 浅视角不稳定，已废弃 |

**效果**：
- Insert 时 WorldXY 来自光标下方真实零件，不再全部叠放于第一个零件
- Move 时深视角稳定，WorldXY 不跳变
- XY 先格点对齐再发射 Z↓ 线，检测到的最高表面与 stud 格点一致
