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
You might have noticed that the implementation has 3 additional Methods.
The `getCurrentInstance()` Method will be used by Forge to load the Information from the given Object (for example from a Player).
The `serializeNBT` and `deserializeNBT` Methods will be used to synchronize the Capability with the Clients. 
We'll talk about that later.
## 2. Registering a simple Capability
To register a Capability to the Moon API and to Forge you need to create a class which will hold your Capability. 
```java
public class TestCapHolder {
    public static final Capability<ITestCap> TEST_CAP = CapabilityManager.get(new CapabilityToken<>() {});
}
```
Then just need to create a `SimpleCapability` object using the `SimpleCapability.of()` Method and register it using `MoonCapabilityHandler.register()`. **This has to be done in the Mod Constructor!** 
```java
SimpleCapability<TestCap> testCapability = SimpleCapability.of(
            new ResourceLocation(MOD_ID, "test"), //Your unique ResourceLocation for this Capability
            CapabilityType.ENTITY, //The Type of this Capability (in this case it will be attached to Players to it's an Entity typed Capability)
            AttachmentPredicate.builder().canAttachToEntity(entity -> entity instanceof Player).build(), //We only want to attach our Capability to Players
            () -> new TestCap(() -> TestCapHolder.TEST_CAP), //This creates a new instance of our Capability implementation
            ITestCap.class, //This is our Capability Interface
            () -> TestCapHolder.TEST_CAP); //This refers to the Capability holder.

MoonCapabilityHandler.register(testCapability);
```

## 3. Synchronizing a simple Capability
Synchronizing the Capability is pretty easy but has be done every time you've changed some value. You need to get your `SimpleCapability` object from the `MoonCapabilityHandler` using the `MoonCapabilityHandler.find` Method. Then apply the new Capability object to the target using `SimpleCapability.sync()`
. In our case this would look like that:

```java
e.getPlayer().getCapability(TestCapHolder.TEST_CAP).ifPresent(iTestCap -> {
    iTestCap.setValue("New Value"); //Change Value
    Optional<SimpleCapability<?>> simpleCapability = MoonCapabilityHandler.find(iTestCap.getClass()); //load simple Capability object
    simpleCapability.ifPresent(capability -> capability.sync(iTestCap, e.getPlayer())); //apply new information
});
```
BOOM!!!! You're Done 👍 