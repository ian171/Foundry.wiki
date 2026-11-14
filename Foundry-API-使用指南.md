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

