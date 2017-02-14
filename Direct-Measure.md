### Direct Measure  API
A direct Measure is used to collect data in physical world. This kind of measure can be executed on Platform Side on on Client Side.

To defined a Direct Measure, implement the IDirectMeasure interface. This interface will be used by the MeasurePlatform to commect  Measurements.

---
```Java
public interface IDirectMeasure {
  public List<IMeasurement> getMeasurement() throws Exception;
  public void setProperties(Map<String,String> properties);
  public Map<String,String> getUpdatedProperties();
}
```
---
* getMeasurement() : Calculate and  Return a  liste of Measurement.
* setProperties() : Use by the platform to communicate a list of properties to the measure implementation.
* getUpdatedProperties() : Use by the measure implementation to update the property list.


### Direct Measure Example
```Java
public class RandomGenerator extends DirectMeasure {

	@Override
	public List<IMeasurement> getMeasurement() throws Exception {
		List<IMeasurement> result = new ArrayList<>();
		
                // Retrive Platform Properties by her name
		int maxRange =  Integer.valueOf(getProperty("MaxRange"));
		int minRange = Integer.valueOf(getProperty("MinRange"));

                // Collect Measure
		Random gen = new Random();
		int value = gen.nextInt(maxRange - minRange) + minRange;
		
                // Create Measurement :  In this case, a simple IntegerMeasurement
		IntegerMeasurement measurement = new IntegerMeasurement();
		measurement.setValue(value);		
		result.add(measurement);

		return result;
	}
}
```