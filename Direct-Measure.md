To defined a Direct Measure, implement the IDirectMeasure interface

---
```Java
public interface IDirectMeasure {
  public List<IMeasurement> getMeasurement() throws Exception;
  public void setProperties(Map<String,String> properties);
  public Map<String,String> getUpdatedProperties();
}
```
---
