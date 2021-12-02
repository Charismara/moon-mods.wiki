# Entity Capability System
This System allows you to store information about Entities with minimal expenditure.

## 1. Creating a simple Capability
To create a Capability with the Moon API you'll need to create an Interface which extends `IMoonCapability` and an implementation of that Interface which extends `AbstractMoonCapability`. Those classes could look for example like that:

Interface
```java
public interface ITestCap extends IMoonCapability {
    void setValue(String value);

    String getValue();
}
```
Implementation of the Interface:
```java
public class TestCap extends AbstractMoonCapability<ITestCap> implements ITestCap {
    private String value = "default";

    public TestCap(Lazy<Capability<ITestCap>> capabilityReference) {
        super(capabilityReference);
    }

    public String getValue() {
        return value;
    }

    public void setValue(String value) {
        this.value = value;
    }

    @Override
    public CompoundTag serializeNBT() {
        CompoundTag nbt = new CompoundTag();
        nbt.putString("value", this.value);
        return nbt;
    }

    @Override
    public void deserializeNBT(CompoundTag nbt) {
        this.value = nbt.getString("value");
    }

    @Override
    protected LazyOptional<ITestCap> getCurrentInstance() {
        return LazyOptional.of(() -> this);
    }
}
```

## 2. Registering a simple Capability
## 3. Synchronizing a simple Capability