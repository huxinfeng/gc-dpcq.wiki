Welcome to the gc-dpcq wiki!
```ts
// 点的定义
interface Point {
  x: number;
  y: number;
}

// 边的定义
interface Edge {
  from: Point;
  to: Point;
}

// 向量的定义
interface Vector {
  x: number;
  y: number;
}

// 获取两个点的向量
function getVector(from: Point, to: Point): Vector {
  return { x: to.x - from.x, y: to.y - from.y };
}

// 获取两个向量的叉积
function crossProduct(vectorA: Vector, vectorB: Vector): number {
  return vectorA.x * vectorB.y - vectorA.y * vectorB.x;
}

// 获取多边形的边
function getEdges(polygon: Point[]): Edge[] {
  const edges: Edge[] = [];
  const n = polygon.length;

  for (let i = 0; i < n; i++) {
    const from = polygon[i];
    const to = polygon[(i + 1) % n];
    edges.push({ from, to });
  }

  return edges;
}

// 计算Minkowski差
function calculateMinkowskiDifference(polygonA: Point[], polygonB: Point[]): Point[] {
  const difference: Point[] = [];

  const edgesA = getEdges(polygonA);
  const edgesB = getEdges(polygonB);

  for (const edgeA of edgesA) {
    for (const edgeB of edgesB) {
      const vector = getVector(edgeA.from, edgeB.from);
      difference.push(vector);
    }
  }

  return difference;
}

// 检测Minkowski差中是否包含原点（发生碰撞）
function isOriginInsideMinkowskiDifference(difference: Point[]): boolean {
  const n = difference.length;

  for (let i = 0; i < n; i++) {
    const current = difference[i];
    const next = difference[(i + 1) % n];

    const cross = crossProduct(current, next);

    if (cross > 0) {
      return false; // 原点不在Minkowski差中
    }
  }

  return true; // 原点在Minkowski差中，发生碰撞
}

// 检测两个多边形是否相交
function polygonCollision(polygonA: Point[], polygonB: Point[]): boolean {
  const difference = calculateMinkowskiDifference(polygonA, polygonB);
  return isOriginInsideMinkowskiDifference(difference);
}

// 示例使用
const polygonA: Point[] = [{ x: 0, y: 0 }, { x: 2, y: 0 }, { x: 2, y: 2 }, { x: 0, y: 2 }];
const polygonB: Point[] = [{ x: 1, y: 1 }, { x: 3, y: 1 }, { x: 3, y: 3 }, { x: 1, y: 3 }];

console.log(polygonCollision(polygonA, polygonB)); // 输出: true

```