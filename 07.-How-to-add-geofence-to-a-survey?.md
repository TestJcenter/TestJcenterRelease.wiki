## Introduction
In this document you will learn how to use geofence to make your surveys more powerful  and reach a larger audience.

## Background
Geofencing is the ability to place a virtual fence around a geographic location such that when a geo-enabled  mobile device enters the radius, a survey can be triggered. 
Using [OnePoint Global Account](https://account.onepointglobal.com/#/login) , the admin can create location based surveys and tag geolocations to them with a predefined radius. OPGSDK has Geofencing functionality through which you can monitor for survey regions. Upon entry or exit from the region, the respondents can be notified to take surveys.
## Get the location based survey list 
Create an AsyncTask<String, Void, ArrayList<[OPGGeofenceSurvey](http://api.1pt.mobi/V3.1/Androiddoc/com/opg/sdk/models/OPGGeofenceSurvey.html)> as mentioned below. In [doInBackground()](https://developer.android.com/reference/android/os/AsyncTask.html#doInBackground(Params...)) call the 'getGeofenceSurveys()' method which will return an array of [OPGGeofenceSurvey](http://api.1pt.mobi/V3.1/Androiddoc/com/opg/sdk/models/OPGGeofenceSurvey.html).
Use Google API’s to get the current location of the device. [How Retrieve Current Location ?](https://developer.android.com/training/location/retrieve-current.html)
```
import com.opg.sdk.OPGSDK;
import com.opg.sdk.models.OPGSurvey;
 
public class SurveyListActivity extends AppCompatActivity
{
   private OPGSDK opgsdk =null ;
   private GoogleApiClient mGoogleApiClient;
 
   @Override
   protected void onCreate(Bundle savedInstanceState){
       super.onCreate(savedInstanceState);
       setContentView(R.layout.survey_list);
       buildGoogleApiClient();
       opgsdk = new OPGSDK();
       OPGSDK.initialize(ADMIN_USERNAME, ADMIN_SHAREDKEY,this);
       //Check the internet connectivity before making API call
      Location mLastLocation = LocationServices.FusedLocationApi.getLastLocation(mGoogleApiClient);
      new SurveyListTask(this,mLastLocation.getLongitude(),mLastLocation.getLatitude());
 
   }

  protected synchronized void buildGoogleApiClient() {
   mGoogleApiClient = new GoogleApiClient.Builder(this)
           .addConnectionCallbacks(this)
           .addOnConnectionFailedListener(this)
           .addApi(LocationServices.API)
           .build();
   mGoogleApiClient.connect();
}
 
private class SurveyListTask extends AsyncTask<Void, Void, List<OPGGeofenceSurvey>>{
 double latitude,longitude;
 
 SurveyListTask (double longitude, double latitude){
  this.longitude = longitude;
  this.latitude = latitude;
 }
 
 @Override
 protected List<OPGGeofenceSurvey> doInBackground(Void... params) {
  try {
	//do authentication before calling this api.
  	opgsdk.authenticate(panellistUserName,panellistpassword,context);
              //OR opgsdk.authenticateWithGoogle(tokenID, context);
              //OR opgsdk.authenticateWithFacebook(tokenID, context);
   return opgsdk.getGeofenceSurveys(SurveyListActivity.this ,(float) latitude, (float)longitude);
 } catch (Exception ex) {
  Log.e("OPGSDK",ex.getMessage());
 }
 return null;
}

 protected void onPostExecute(final List<OPGGeofenceSurvey> opgGeofenceSurveys){
   super.onPostExecute(opgSurveys);  
  }
 }
}
```

## Set up for geofence monitoring
The first step in requesting geofence monitoring is to request the necessary permission. To use Geofencing, your App must request [ACCESS_FINE_LOCATION](https://developer.android.com/reference/android/Manifest.permission.html#ACCESS_FINE_LOCATION) and [ACCESS_COARSE_LOCATION](https://developer.android.com/reference/android/Manifest.permission.html#ACCESS_COARSE_LOCATION). To request this permission, add the following element as a child element of the <[MANIFEST](https://developer.android.com/guide/topics/manifest/manifest-element.html)> element in your App manifest:
```
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
```

## Configure Geofence Type(Enter or Exit with time)
By using [OnePoint Global Account](https://account.onepointglobal.com/#/login) you can send a specific survey invitation when a person enters, exits or even when they stay in store/location for a defined period.You can activate and deactivate surveys based on particular location. You can set the time to trigger surveys at the point of entry of the location.
Refer the below image to configure geofence type in [OnePoint Global Account](https://account.onepointglobal.com/#/login)
<p align="center">
<img src ="https://user-images.githubusercontent.com/26483692/33700677-bac94fae-db40-11e7-9692-0c159cca72f9.PNG"/>
</p>

## Start geofence monitoring 
OPGSDK provides a method to start the geofence monitoring. The **startGeofencingMonitor()** will start monitoring for the geofence surveys list provided and if any event occurs (such as Survey location Enter/Exit etc.) it will trigger the [OPGGeofenceTriggerEvents](http://api.1pt.mobi/V3.1/Androiddoc/com/opg/sdk/geofence/OPGGeofenceTriggerEvents.html) object callback methods. It takes a list of [OPGGeofenceSurvey](http://api.1pt.mobi/V3.1/Androiddoc/com/opg/sdk/models/OPGGeofenceSurvey.html) objects which can be obtained by using the above **getGeofenceSurveys()** method, and those survey locations are monitored by the OPGSDK. When OPGSDK detects that respondent has entered or exited a geofence, it calls the respective callback method **didEnterRegion(Location regionEntered, List<OPGGeofenceSurvey> opgGeofenceList)** / **didExitRegion(Location regionExited, List<OPGGeofenceSurvey> opgGeofenceList)** where the user can be notified about the event of entry/exit by writing simple local notifications. If any error occurs this method will throw an [OPGException](http://../JavaDocs/com/opg/sdk/exceptions/OPGException.html).
```
opgsdk.startGeofencingMonitor(mContext, mGoogleApiClient, geofenceSurveys , new OPGGeofenceTriggerEvents() {
 
  /**This callback method is triggered when you start or stop geofence monitoring. You get the object 
     in onResult(). It has method to isSuccess() which will tell whether geofence monitor has started/stopped successfully 
     or not.
     */
    @Override
    public void onResult(OPGGeofenceStatus opgGeofenceStatus) {
       
    }

    /**This callback method is triggered when the device enters in any of the provided geofence
     * areas and it provides the location of the entered/exit region and the available list of
     *  OPGGeofenceSurveys present in that region/location.
     */
    @Override
    public void didEnterSurveyRegion(Location location, List<OPGGeofenceSurvey> list) {

    }

    /** This callback method is triggered when the device exits in any of the provided geofence areas
     * and it provides the location of the exited region and the exited list of OPGGeofenceSurveys in
     * that region/location.
     */
    @Override
    public void didExitSurveyRegion(Location location, List<OPGGeofenceSurvey> list) {

    }

});
```
[OPGGeofenceStatus class reference](http://api.1pt.mobi/V3.1/Androiddoc/com/opg/sdk/models/OPGGeofenceStatus.html)

## Stop geofence monitoring
Stopping geofence monitoring when it is no longer needed or desired can help save battery power and CPU cycles on the device. OPGSDK provides a method to stop the geofence monitoring. The stopGeofencingMonitor() will stop geofence monitoring. If any error occurred this method will throw an [OPGException](http://api.1pt.mobi/V3.1/Androiddoc/com/opg/sdk/exceptions/OPGException.html).  
The following snippet removes geofences.
```
opgsdk.stoptGeofencingMonitor(mContext, mGoogleApiClient, new OPGGeofenceTriggerEvents() {
    @Override
    public void onResult(OPGGeofenceStatus opgGeofenceStatus) {
        
    }

    @Override
    public void didEnterSurveyRegion(Location location, List<OPGGeofenceSurvey> list) {

    }

    @Override
    public void didExitSurveyRegion(Location location, List<OPGGeofenceSurvey> list) {

    }
});
```
## What's next?
[How to integrate offline surveys?](https://github.com/OnePointGlobal/OnePoint-Global-Mobile-App-SDK-Android/wiki/08.-How-to-integrate-offline-surveys%3F)
 
