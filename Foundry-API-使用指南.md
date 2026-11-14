> **Foundry** 是一个现代化的 Minecraft 技术框架，提供了能源、流体、机器和 GUI 系统的完整 API。

## 目录

- [快速开始](#快速开始)
- [依赖配置](#依赖配置)
- [核心概念](#核心概念)
  - [注册系统](#注册系统)
  - [能力系统](#能力系统)
  - [单位和容量](#单位和容量)
- [创建自定义方块](#创建自定义方块)
- [创建机器](#创建机器)
- [能源系统](#能源系统)
- [流体系统](#流体系统)
- [GUI 系统](#gui-系统)
- [NBT序列化](#NBT序列化)
- [配方系统](#配方系统)
- [最佳实践](#最佳实践)

---

## 快速开始

### 1. 添加依赖

在你的 `build.gradle.kts` 中添加:

```kotlin
repositories {
    maven {
        url = uri("https://maven.pkg.github.com/ian171/Foundry")
        credentials {
            username = "your-github-username"
            password = "your-github-token"
        }
    }
}

dependencies {
    compileOnly("io.github.ian171:foundry:0.0.1.2-SNAPSHOT")
}
```

### 2. 在 plugin.yml 中声明依赖

```yaml
name: YourPlugin
version: 1.0.0
main: com.example.yourplugin.YourPlugin
depend: [Foundry]
api-version: 1.21
```

### 3. 创建你的第一个方块

```java
package com.example.yourplugin;

import cn.epicmc.foundry.api.annotations.Foundry;
import cn.epicmc.foundry.api.annotations.FoundryBlock;
import org.bukkit.Material;

@Foundry(namespace = "yourplugin", id = "example_block")
@FoundryBlock(
    material = Material.NOTE_BLOCK,
    hardness = 3.0f,
    resistance = 5.0f
)
public class ExampleBlock {
    // Foundry 会自动注册这个方块
}
```

---

## 依赖配置

### Maven

```xml
<repositories>
    <repository>
        <id>github-foundry</id>
        <url>https://maven.pkg.github.com/ian171/Foundry</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>io.github.ian171</groupId>
        <artifactId>foundry</artifactId>
        <version>0.0.1.2-SNAPSHOT</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

### Gradle (Kotlin DSL)

```kotlin
repositories {
    maven {
        url = uri("https://maven.pkg.github.com/ian171/Foundry")
        credentials {
            username = project.findProperty("gpr.user") as String? ?: System.getenv("GITHUB_ACTOR")
            password = project.findProperty("gpr.token") as String? ?: System.getenv("GITHUB_TOKEN")
        }
    }
}

dependencies {
    compileOnly("io.github.ian171:foundry:0.0.1.2-SNAPSHOT")
}
```

---

## 核心概念

### 注册系统

Foundry 使用类型安全的注册表系统来管理所有内容。

#### 访问注册表

```java
import cn.epicmc.foundry.api.FoundryAPI;
import cn.epicmc.foundry.api.registry.RegistryManager;

// 获取注册管理器
RegistryManager manager = FoundryAPI.getRegistryManager();

// 访问特定注册表
Registry<EnergyUnit> energyUnits = manager.getRegistry(FoundryRegistries.ENERGY_UNITS);
```

#### 注册自定义内容

```java
// 在插件启动时
public class YourPlugin extends JavaPlugin {
    
    @Override
    public void onEnable() {
        // 确保 Foundry 已初始化
        if (!FoundryAPI.isInitialized()) {
            getLogger().severe("Foundry not loaded!");
            getServer().getPluginManager().disablePlugin(this);
            return;
        }
        
        registerCustomContent();
    }
    
    private void registerCustomContent() {
        RegistryManager manager = FoundryAPI.getRegistryManager();
        
        // 获取可变注册表（仅在注册阶段可用）
        MutableRegistry<EnergyUnit> registry = 
            manager.getMutableRegistry(FoundryRegistries.ENERGY_UNITS);
        
        // 注册自定义能源单位
        EnergyUnit myUnit = new EnergyUnit(...);
        registry.register(new NamespacedKey("yourplugin", "my_energy"), myUnit);
    }
}
```

### 能力系统 (Capability System)

能力系统允许方块和机器声明它们支持的功能，而无需硬编码依赖。

#### 核心概念

- **Capability**: 标记接口，表示一种能力（如能源处理、流体存储）
- **CapabilityProvider**: 提供能力的对象
- **CapabilityKey**: 类型安全的能力标识符
- **Direction**: 访问方向（上下东西南北）

#### 查询能力

```java
import cn.epicmc.foundry.api.capability.*;

// 检查机器是否支持能源
if (machine.hasCapability(FoundryCapabilities.ENERGY)) {
    // 获取能源处理器
    Optional<EnergyHandler> handler = 
        machine.getCapability(FoundryCapabilities.ENERGY, Direction.UP);
    
    handler.ifPresent(h -> {
        // 插入 1000 能源
        double inserted = h.insert(1000.0, false);
        System.out.println("Inserted: " + inserted + " EU");
    });
}
```

#### 实现能力提供者

```java
public class MyMachine implements CapabilityProvider {
    
    private final EnergyStorage energy = new SimpleEnergyStorage(10000);
    private final FluidTank tank = new SimpleTank(16000);
    
    @Override
    public <T extends Capability> Optional<T> getCapability(
        CapabilityKey<T> key, 
        Direction side
    ) {
        // 提供能源能力（所有方向）
        if (key == FoundryCapabilities.ENERGY) {
            return Optional.of(key.getType().cast(energy));
        }
        
        // 提供流体能力（仅顶部和底部）
        if (key == FoundryCapabilities.FLUID && 
            (side == Direction.UP || side == Direction.DOWN)) {
            return Optional.of(key.getType().cast(tank));
        }
        
        return Optional.empty();
    }
    
    @Override
    public Set<CapabilityKey<?>> getCapabilities() {
        return Set.of(
            FoundryCapabilities.ENERGY,
            FoundryCapabilities.FLUID
        );
    }
}
```

### 单位和容量

Foundry 提供了类型安全的物理单位系统。

#### 能源单位

```java
import cn.epicmc.foundry.api.unit.EnergyUnit;
import cn.epicmc.foundry.api.Capacity;

// 创建能量容量
Capacity<EnergyUnit> energy = new Capacity<>(1000.0, EnergyUnit.JOULE);

// 单位转换
double inRF = energy.convertTo(EnergyUnit.RF); // Redstone Flux
double inEU = energy.convertTo(EnergyUnit.EU); // Energy Unit

// 容量运算
Capacity<EnergyUnit> doubled = energy.multiply(2.0);
Capacity<EnergyUnit> combined = energy.add(new Capacity<>(500.0, EnergyUnit.JOULE));
```

#### 流体单位

```java
import cn.epicmc.foundry.api.unit.FluidUnit;

// 创建流体容量
Capacity<FluidUnit> fluid = new Capacity<>(1000.0, FluidUnit.MILLIBUCKET);

// 转换为桶
double buckets = fluid.convertTo(FluidUnit.BUCKET); // 1.0

// 转换为升
double liters = fluid.convertTo(FluidUnit.LITER); // 1.0
```

---

## 创建自定义方块

### 基础方块

```java
package com.example.yourplugin.blocks;

import cn.epicmc.foundry.api.annotations.Foundry;
import cn.epicmc.foundry.api.annotations.FoundryBlock;
import org.bukkit.Material;

@Foundry(
    namespace = "yourplugin",
    id = "copper_ore",
    name = "Copper Ore",
    description = "A block of copper ore"
)
@FoundryBlock(
    material = Material.NOTE_BLOCK,
    hardness = 3.0f,
    resistance = 3.0f,
    requiresTool = true
)
public class CopperOre {
    // 基础方块不需要实现任何方法
    // Foundry 会处理注册和基础功能
}
```

---

## 创建机器

### 简单发电机

```java
package com.example.yourplugin.machines;

import cn.epicmc.foundry.api.annotations.*;
import cn.epicmc.foundry.api.capability.*;
import org.bukkit.Material;

@Foundry(namespace = "yourplugin", id = "coal_generator")
@FoundryBlock(material = Material.NOTE_BLOCK, isMachine = true)
@FoundryMachine(tickInterval = 20, alwaysTick = false)
@ProvideCapability(EnergyHandler.class)
public class CoalGenerator implements CapabilityProvider {
    
    private final EnergyStorage energy = new SimpleEnergyStorage(10000);
    private int burnTime = 0;
    
    // 每秒执行一次
    public void tick() {
        if (burnTime > 0) {
            // 燃烧中，生成能源
            energy.insert(100.0, false);
            burnTime--;
        } else {
            // 尝试消耗燃料
            tryConsumeFuel();
        }
    }
    
    private void tryConsumeFuel() {
        // 检查输入槽是否有煤炭
        // 如果有，设置 burnTime = 80 (80秒)
    }
    
    @Override
    public <T extends Capability> Optional<T> getCapability(
        CapabilityKey<T> key, 
        Direction side
    ) {
        if (key == FoundryCapabilities.ENERGY) {
            return Optional.of(key.getType().cast(energy));
        }
        return Optional.empty();
    }
    
    @Override
    public Set<CapabilityKey<?>> getCapabilities() {
        return Set.of(FoundryCapabilities.ENERGY);
    }
}
```

### 多能力机器（电动熔炉）

```java
package com.example.yourplugin.machines;

import cn.epicmc.foundry.api.annotations.*;
import cn.epicmc.foundry.api.capability.*;
import org.bukkit.Material;
import org.bukkit.inventory.ItemStack;

@Foundry(namespace = "yourplugin", id = "electric_furnace")
@FoundryBlock(material = Material.NOTE_BLOCK, isMachine = true)
@FoundryMachine(
    tickInterval = 5,
    alwaysTick = false,
    processesRecipes = true
)
@RequireCapabilities({
    @RequireCapability(EnergyHandler.class),
    @RequireCapability(ItemHandler.class)
})
public class ElectricFurnace implements CapabilityProvider {
    
    private final EnergyStorage energy = new SimpleEnergyStorage(10000);
    private final SimpleItemHandler items = new SimpleItemHandler(3); // 输入、输出、燃料槽
    private int progress = 0;
    private static final int MAX_PROGRESS = 100;
    private static final double ENERGY_PER_TICK = 20.0;
    
    public void tick() {
        if (!hasRecipe()) return;
        
        // 检查能源
        if (energy.extract(ENERGY_PER_TICK, true) < ENERGY_PER_TICK) {
            return; // 能源不足
        }
        
        // 消耗能源并增加进度
        energy.extract(ENERGY_PER_TICK, false);
        progress++;
        
        if (progress >= MAX_PROGRESS) {
            // 完成配方
            processRecipe();
            progress = 0;
        }
    }
    
    private boolean hasRecipe() {
        ItemStack input = items.getStackInSlot(0);
        return !input.isEmpty() && canSmelt(input);
    }
    
    private boolean canSmelt(ItemStack input) {
        // 检查是否可以熔炼
        return true; // 简化示例
    }
    
    private void processRecipe() {
        ItemStack input = items.getStackInSlot(0);
        ItemStack output = getSmeltResult(input);
        
        // 消耗输入
        input.setAmount(input.getAmount() - 1);
        items.setStackInSlot(0, input);
        
        // 添加输出
        ItemStack currentOutput = items.getStackInSlot(1);
        if (currentOutput.isEmpty()) {
            items.setStackInSlot(1, output);
        } else {
            currentOutput.setAmount(currentOutput.getAmount() + output.getAmount());
        }
    }
    
    private ItemStack getSmeltResult(ItemStack input) {
        // 获取熔炼结果
        return new ItemStack(Material.IRON_INGOT);
    }
    
    @Override
    public <T extends Capability> Optional<T> getCapability(
        CapabilityKey<T> key,
        Direction side
    ) {
        // 能源可以从所有方向访问
        if (key == FoundryCapabilities.ENERGY) {
            return Optional.of(key.getType().cast(energy));
        }
        
        // 物品处理根据方向不同
        if (key == FoundryCapabilities.ITEM) {
            return Optional.of(key.getType().cast(
                new DirectionalItemHandler(items, side)
            ));
        }
        
        return Optional.empty();
    }
    
    @Override
    public Set<CapabilityKey<?>> getCapabilities() {
        return Set.of(
            FoundryCapabilities.ENERGY,
            FoundryCapabilities.ITEM
        );
    }
    
    public int getProgress() {
        return progress;
    }
    
    public double getEnergyStored() {
        return energy.getStored();
    }
}
```

---

## 能源系统

### 能源存储

```java
package com.example.yourplugin.energy;

import cn.epicmc.foundry.api.capability.Capability;

public interface EnergyHandler extends Capability {
    
    /**
     * 插入能源
     * @param amount 要插入的能源量
     * @param simulate 是否模拟（不实际修改）
     * @return 实际插入的能源量
     */
    double insert(double amount, boolean simulate);
    
    /**
     * 提取能源
     * @param amount 要提取的能源量
     * @param simulate 是否模拟
     * @return 实际提取的能源量
     */
    double extract(double amount, boolean simulate);
    
    /**
     * 获取已存储的能源
     */
    double getStored();
    
    /**
     * 获取最大容量
     */
    double getCapacity();
    
    /**
     * 检查是否可以插入
     */
    default boolean canInsert() {
        return getStored() < getCapacity();
    }
    
    /**
     * 检查是否可以提取
     */
    default boolean canExtract() {
        return getStored() > 0;
    }
}
```

### 简单能源存储实现

```java
package com.example.yourplugin.energy;

public class SimpleEnergyStorage implements EnergyHandler {
    
    private double stored;
    private final double capacity;
    private final double maxInsert;
    private final double maxExtract;
    
    public SimpleEnergyStorage(double capacity) {
        this(capacity, capacity, capacity);
    }
    
    public SimpleEnergyStorage(double capacity, double maxTransfer) {
        this(capacity, maxTransfer, maxTransfer);
    }
    
    public SimpleEnergyStorage(double capacity, double maxInsert, double maxExtract) {
        this.capacity = capacity;
        this.maxInsert = maxInsert;
        this.maxExtract = maxExtract;
        this.stored = 0;
    }
    
    @Override
    public double insert(double amount, boolean simulate) {
        double inserted = Math.min(capacity - stored, Math.min(maxInsert, amount));
        if (!simulate) {
            stored += inserted;
        }
        return inserted;
    }
    
    @Override
    public double extract(double amount, boolean simulate) {
        double extracted = Math.min(stored, Math.min(maxExtract, amount));
        if (!simulate) {
            stored -= extracted;
        }
        return extracted;
    }
    
    @Override
    public double getStored() {
        return stored;
    }
    
    @Override
    public double getCapacity() {
        return capacity;
    }
    
    public void setStored(double stored) {
        this.stored = Math.max(0, Math.min(capacity, stored));
    }
}
```

### 能源网络连接

```java
package com.example.yourplugin.energy;

import cn.epicmc.foundry.api.capability.Direction;
import org.bukkit.block.Block;

public class EnergyNetworkHelper {
    
    /**
     * 将能源分配给相邻方块
     */
    public static void distributeEnergy(Block source, EnergyHandler handler, double amount) {
        // 获取所有相邻方块
        for (Direction dir : Direction.values()) {
            Block adjacent = getAdjacentBlock(source, dir);
            
            // 获取相邻方块的能源能力
            Optional<EnergyHandler> adjacentHandler = 
                getEnergyHandler(adjacent, dir.getOpposite());
            
            adjacentHandler.ifPresent(h -> {
                if (h.canInsert()) {
                    // 尝试提取并插入
                    double extracted = handler.extract(amount, true);
                    double inserted = h.insert(extracted, true);
                    
                    if (inserted > 0) {
                        handler.extract(inserted, false);
                        h.insert(inserted, false);
                    }
                }
            });
        }
    }
    
    private static Block getAdjacentBlock(Block block, Direction dir) {
        return block.getRelative(dir.toBlockFace());
    }
    
    private static Optional<EnergyHandler> getEnergyHandler(Block block, Direction side) {
        // 从方块获取 CapabilityProvider
        // 这取决于你的实现
        return Optional.empty();
    }
}
```

---

## 流体系统

### 流体处理器

```java
package com.example.yourplugin.fluid;

import cn.epicmc.foundry.api.capability.Capability;
import org.bukkit.Material;

public interface FluidHandler extends Capability {
    
    /**
     * 获取流体槽数量
     */
    int getTanks();
    
    /**
     * 获取指定槽的流体栈
     */
    FluidStack getFluidInTank(int tank);
    
    /**
     * 获取指定槽的容量
     */
    int getTankCapacity(int tank);
    
    /**
     * 填充流体
     * @param resource 要填充的流体栈
     * @param simulate 是否模拟
     * @return 实际填充的流体量
     */
    int fill(FluidStack resource, boolean simulate);
    
    /**
     * 排出流体
     * @param maxDrain 最大排出量
     * @param simulate 是否模拟
     * @return 排出的流体栈
     */
    FluidStack drain(int maxDrain, boolean simulate);
    
    /**
     * 排出指定类型的流体
     */
    FluidStack drain(FluidStack resource, boolean simulate);
}
```

### 简单流体槽实现

```java
package com.example.yourplugin.fluid;

import org.bukkit.Material;

public class SimpleTank implements FluidHandler {
    
    private FluidStack stored = FluidStack.EMPTY;
    private final int capacity;
    
    public SimpleTank(int capacity) {
        this.capacity = capacity;
    }
    
    @Override
    public int getTanks() {
        return 1;
    }
    
    @Override
    public FluidStack getFluidInTank(int tank) {
        return stored;
    }
    
    @Override
    public int getTankCapacity(int tank) {
        return capacity;
    }
    
    @Override
    public int fill(FluidStack resource, boolean simulate) {
        if (resource.isEmpty()) {
            return 0;
        }
        
        if (stored.isEmpty()) {
            int filled = Math.min(capacity, resource.getAmount());
            if (!simulate) {
                stored = new FluidStack(resource.getFluid(), filled);
            }
            return filled;
        }
        
        if (!stored.isFluidEqual(resource)) {
            return 0; // 不同类型的流体
        }
        
        int filled = Math.min(capacity - stored.getAmount(), resource.getAmount());
        if (!simulate && filled > 0) {
            stored.grow(filled);
        }
        return filled;
    }
    
    @Override
    public FluidStack drain(int maxDrain, boolean simulate) {
        if (stored.isEmpty() || maxDrain <= 0) {
            return FluidStack.EMPTY;
        }
        
        int drained = Math.min(stored.getAmount(), maxDrain);
        FluidStack result = new FluidStack(stored.getFluid(), drained);
        
        if (!simulate) {
            stored.shrink(drained);
            if (stored.getAmount() <= 0) {
                stored = FluidStack.EMPTY;
            }
        }
        
        return result;
    }
    
    @Override
    public FluidStack drain(FluidStack resource, boolean simulate) {
        if (stored.isEmpty() || !stored.isFluidEqual(resource)) {
            return FluidStack.EMPTY;
        }
        return drain(resource.getAmount(), simulate);
    }
}
```

### 流体栈类

```java
package com.example.yourplugin.fluid;

import org.bukkit.Material;

public class FluidStack {
    
    public static final FluidStack EMPTY = new FluidStack(Material.AIR, 0);
    
    private final Material fluid;
    private int amount;
    
    public FluidStack(Material fluid, int amount) {
        this.fluid = fluid;
        this.amount = amount;
    }
    
    public Material getFluid() {
        return fluid;
    }
    
    public int getAmount() {
        return amount;
    }
    
    public boolean isEmpty() {
        return fluid == Material.AIR || amount <= 0;
    }
    
    public boolean isFluidEqual(FluidStack other) {
        return fluid == other.fluid;
    }
    
    public void grow(int amount) {
        this.amount += amount;
    }
    
    public void shrink(int amount) {
        this.amount -= amount;
    }
    
    public FluidStack copy() {
        return new FluidStack(fluid, amount);
    }
}
```
---
## NBT序列化

### 使用NBTUtil创建NBT

``` java
private void saveLocation(PersistentDataContainer container, Location loc) {
        if (loc.getWorld() != null) {
            NBTUtil.setString(container, "world", loc.getWorld().getUID().toString());
        }
        NBTUtil.setDouble(container, "x", loc.getX());
        NBTUtil.setDouble(container, "y", loc.getY());
        NBTUtil.setDouble(container, "z", loc.getZ());
        NBTUtil.setFloat(container, "yaw", loc.getYaw());
        NBTUtil.setFloat(container, "pitch", loc.getPitch());
    }
```

---

## GUI 系统

### 创建简单 GUI

```java
package com.example.yourplugin.gui;

import cn.epicmc.gui.GuiBuilder;
import cn.epicmc.gui.GuiScreen;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;

public class MachineGui {
    
    public static void open(Player player, ElectricFurnace machine) {
        GuiScreen gui = GuiBuilder.create("Electric Furnace", 9 * 3)
            // 输入槽（位置 10）
            .slot(10, machine.getInputSlot(), (p, item) -> {
                machine.setInput(item);
            })
            // 输出槽（位置 16）
            .slot(16, machine.getOutputSlot(), null) // 只读
            // 进度条（位置 13）
            .progressBar(13, machine.getProgress(), machine.getMaxProgress())
            // 能源显示（位置 22）
            .energyDisplay(22, machine.getEnergyStored(), machine.getEnergyCapacity())
            .build();
        
        gui.open(player);
    }
}
```

---

## 配方系统

### 定义配方

```java
package com.example.yourplugin.recipes;

import cn.epicmc.foundry.api.recipe.Recipe;
import cn.epicmc.foundry.api.recipe.RecipeType;
import org.bukkit.Material;
import org.bukkit.inventory.ItemStack;

public class SmeltingRecipe implements Recipe {
    
    private final ItemStack input;
    private final ItemStack output;
    private final double energyCost;
    private final int processingTime;
    
    public SmeltingRecipe(ItemStack input, ItemStack output, double energyCost, int time) {
        this.input = input;
        this.output = output;
        this.energyCost = energyCost;
        this.processingTime = time;
    }
    
    public boolean matches(ItemStack input) {
        return this.input.isSimilar(input) && input.getAmount() >= this.input.getAmount();
    }
    
    public ItemStack getOutput() {
        return output.clone();
    }
    
    public double getEnergyCost() {
        return energyCost;
    }
    
    public int getProcessingTime() {
        return processingTime;
    }
}
```

---

## 最佳实践

### 1. 能力系统使用

✅ **推荐做法**:
```java
// 始终检查能力是否存在
Optional<EnergyHandler> handler = machine.getCapability(FoundryCapabilities.ENERGY, Direction.UP);
handler.ifPresent(h -> {
    h.insert(1000.0, false);
});
```

❌ **避免**:
```java
// 不要假设能力存在
EnergyHandler handler = machine.getCapability(FoundryCapabilities.ENERGY, Direction.UP).get();
handler.insert(1000.0, false); // 可能抛出 NoSuchElementException
```

### 2. 模拟操作

✅ **推荐做法**:
```java
// 先模拟检查是否可行
double canInsert = handler.insert(amount, true);
if (canInsert > 0) {
    // 再执行实际操作
    handler.insert(amount, false);
}
```

### 3. 线程安全

所有能力的实现应该是线程安全的，特别是在异步环境中：

```java
public class ThreadSafeEnergyStorage implements EnergyHandler {
    private final AtomicDouble stored = new AtomicDouble(0);
    private final double capacity;
    
    @Override
    public double insert(double amount, boolean simulate) {
        if (simulate) {
            return Math.min(capacity - stored.get(), amount);
        }
        
        // 原子性更新
        return stored.updateAndGet(current -> 
            Math.min(capacity, current + amount)
        ) - stored.get() + amount;
    }
}
```

### 4. 性能优化

- 缓存能力查询结果
- 使用合适的 tick 间隔
- 避免不必要的方块更新

```java
@FoundryMachine(
    tickInterval = 20,  // 每秒一次足够
    alwaysTick = false  // 玩家不在附近时暂停
)
```

### 5. 数据持久化

使用 Foundry 的持久化系统保存机器状态：

```java
public class MyMachine {
    
    public void save(CompoundTag tag) {
        tag.putDouble("energy", energy.getStored());
        tag.putInt("progress", progress);
    }
    
    public void load(CompoundTag tag) {
        energy.setStored(tag.getDouble("energy"));
        progress = tag.getInt("progress");
    }
}
```

---

## 完整示例

查看 `/examples` 目录下的完整示例项目：

- `example-energy/` - 能源系统示例
- `example-machine/` - 机器实现示例
- `example-industrial/` - 工业系统示例

---

## 支持和文档

- **GitHub**: https://github.com/ian171/Foundry
- **Issues**: https://github.com/ian171/Foundry/issues
- **Wiki**: https://github.com/ian171/Foundry/wiki

---

## 许可证

Foundry 使用 GPL-3.0 许可证。详见 [LICENSE](../LICENSE) 文件。


