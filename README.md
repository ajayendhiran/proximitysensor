# Ex.No:5 Develop a simple application for proximity sensor using Sensor Manager in android studio.


## AIM:

To develop a sensor application for proximity sensor using sensor manager in Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Min.required Giraffe)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as proximitysensor and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Display process of proximitysensor in android mobile devices.

Step 7: Save and run the application.

## PROGRAM:
```
/*
Program to print the process of proximitysensor in android mobile devices”.
Developed by:Jayendhiran A
Registeration Number :212225230115

main:
package com.example.proximitysensorapp;

import android.hardware.Sensor;
import android.hardware.SensorEvent;
import android.hardware.SensorEventListener;
import android.hardware.SensorManager;
import android.os.Bundle;
import android.widget.TextView;
import android.widget.Toast;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity implements SensorEventListener {

    private SensorManager sensorManager;
    private Sensor proximitySensor;
    private TextView tvStatus;
    private TextView tvSensorInfo;
    private TextView tvDistance;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        tvStatus = findViewById(R.id.tvStatus);
        tvSensorInfo = findViewById(R.id.tvSensorInfo);
        tvDistance = findViewById(R.id.tvDistance);

        sensorManager = (SensorManager) getSystemService(SENSOR_SERVICE);

        if (sensorManager != null) {
            proximitySensor = sensorManager.getDefaultSensor(Sensor.TYPE_PROXIMITY);
        }

        if (proximitySensor == null) {
            tvStatus.setText("This device has NO proximity sensor.");
            tvSensorInfo.setText("No hardware sensor detected.");
            tvDistance.setText("Distance: N/A");
            Toast.makeText(this, "No proximity sensor found", Toast.LENGTH_LONG).show();
        } else {
            tvSensorInfo.setText("Sensor: " + proximitySensor.getName() +
                    "\nMax Range: " + proximitySensor.getMaximumRange() + " cm");
            tvStatus.setText("Proximity Sensor Ready");
            tvDistance.setText("Cover top of phone to test");
        }
    }

    @Override
    protected void onResume() {
        super.onResume();

        if (proximitySensor != null && sensorManager != null) {
            sensorManager.registerListener(this, proximitySensor,
                    SensorManager.SENSOR_DELAY_UI);
        }
    }

    @Override
    protected void onPause() {
        super.onPause();

        if (sensorManager != null) {
            sensorManager.unregisterListener(this);
        }
    }

    @Override
    public void onSensorChanged(SensorEvent event) {

        if (event.sensor.getType() == Sensor.TYPE_PROXIMITY) {

            float distance = event.values[0];
            float maxRange = proximitySensor.getMaximumRange();

            if (distance < maxRange) {
                tvStatus.setText("Object is NEAR");
                tvDistance.setText("Raw Value: " + distance + " cm (Max Range: " + maxRange + " cm)");

                getWindow().getDecorView().setBackgroundColor(
                        getResources().getColor(android.R.color.holo_red_dark));
            } else {
                tvStatus.setText("Object is FAR");
                tvDistance.setText("Raw Value: " + distance + " cm (Max Range: " + maxRange + " cm)");

                getWindow().getDecorView().setBackgroundColor(
                        getResources().getColor(android.R.color.holo_green_dark));
            }
        }
    }

    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy) {
    }
}

activity:
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="24dp">

    <TextView
        android:id="@+id/tvTitle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Proximity Sensor"
        android:textSize="28sp"
        android:textStyle="bold"
        android:layout_marginBottom="24dp"/>

    <TextView
        android:id="@+id/tvSensorInfo"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Detecting sensor..."
        android:textSize="14sp"
        android:gravity="center"
        android:layout_marginBottom="32dp"/>

    <TextView
        android:id="@+id/tvStatus"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Waiting for sensor data..."
        android:textSize="24sp"
        android:textStyle="bold"
        android:gravity="center"
        android:layout_marginBottom="16dp"/>

    <TextView
        android:id="@+id/tvDistance"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Raw Value: --"
        android:textSize="18sp"
        android:gravity="center"
        android:layout_marginBottom="32dp"/>

    <TextView
        android:id="@+id/tvNote"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Note: Most Android phones use binary proximity sensors (0 cm for NEAR, Max Range for FAR) rather than continuous distance measurements."
        android:textSize="12sp"
        android:gravity="center"
        android:alpha="0.8"/>

</LinearLayout>


*/
```

## OUTPUT

<img width="1870" height="1055" alt="Screenshot 2026-12-01 085946" src="https://github.com/user-attachments/assets/3ec792f4-cdf4-4352-b09a-267877613a59" />

<img width="1080" height="2436" alt="Screenshot_20261202-215759 jpg" src="https://github.com/user-attachments/assets/4d99e7aa-10dd-4169-8464-968440569dfd" />


<img width="1080" height="2436" alt="Screenshot_20261202-215820 jpg" src="https://github.com/user-attachments/assets/1a516ab8-01f2-465e-b83f-41f60a9f1400" />


## RESULT
Thus a Simple Android Application to display the details of proximity sensor using sensor manager in Android Studio is developed and executed successfully.
