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
Developed by: SAKTHIVEL S
Registeration Number : 212223220090
*/
```
## XML Code : 
```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="16dp">

    <TextView
        android:id="@+id/tvTitle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/proximity_sensor_title"
        android:textSize="28sp"
        android:textStyle="bold"
        android:layout_marginBottom="40dp"/>

    <TextView
        android:id="@+id/tvStatus"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/waiting_for_sensor_data"
        android:textSize="22sp"
        android:gravity="center"/>

</LinearLayout>
```

## Java Code :
```
package com.example.proximitysensorapp;

import android.hardware.Sensor;
import android.hardware.SensorEvent;
import android.hardware.SensorEventListener;
import android.hardware.SensorManager;
import android.os.Bundle;
import android.widget.TextView;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;
import androidx.core.content.ContextCompat;

public class MainActivity extends AppCompatActivity
        implements SensorEventListener {

    private SensorManager sensorManager;
    private Sensor proximitySensor;
    private TextView tvStatus;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        tvStatus = findViewById(R.id.tvStatus);

        sensorManager = (SensorManager)
                getSystemService(SENSOR_SERVICE);

        if (sensorManager != null) {
            proximitySensor = sensorManager.getDefaultSensor(
                    Sensor.TYPE_PROXIMITY);
        }

        if (proximitySensor == null) {
            tvStatus.setText(R.string.no_proximity_sensor);

            Toast.makeText(this,
                    R.string.no_proximity_sensor_toast,
                    Toast.LENGTH_LONG).show();

        } else {
            tvStatus.setText(R.string.proximity_sensor_ready);
        }
    }

    @Override
    protected void onResume() {
        super.onResume();

        if (proximitySensor != null) {
            sensorManager.registerListener(
                    this,
                    proximitySensor,
                    SensorManager.SENSOR_DELAY_NORMAL);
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

                tvStatus.setText(getString(R.string.object_near, distance));

                getWindow().getDecorView().setBackgroundColor(
                        ContextCompat.getColor(this, android.R.color.holo_red_dark));

            } else {

                tvStatus.setText(getString(R.string.object_far, distance));

                getWindow().getDecorView().setBackgroundColor(
                        ContextCompat.getColor(this, android.R.color.holo_green_dark));
            }
        }
    }

    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy) {
        // Not required
    }
}

```

## OUTPUT

<img width="1025" height="596" alt="Screenshot 2026-11-30 161812" src="https://github.com/user-attachments/assets/f8e804bb-1d98-46f5-815b-bee68a9e5a12" />

<img width="1041" height="612" alt="image" src="https://github.com/user-attachments/assets/a8b9e30f-dd1f-44b2-9a49-8a04abada76e" />




## RESULT
Thus a Simple Android Application to display the details of proximity sensor using sensor manager in Android Studio is developed and executed successfully.
