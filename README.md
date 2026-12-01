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
Developed by: SHARUKESH R
Registeration Number :212223220106
*/
```
MainActivity.java

package com.example.proximitysensorapp;

import android.hardware.Sensor;
import android.hardware.SensorEvent;
import android.hardware.SensorEventListener;
import android.hardware.SensorManager;
import android.os.Bundle;
import android.widget.TextView;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity
        implements SensorEventListener {

    private SensorManager sensorManager;
    private Sensor proximitySensor;
    private TextView tvStatus;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // Connect Java code with XML layout
        setContentView(R.layout.activity_main);

        // Connect TextView
        tvStatus = findViewById(R.id.tvStatus);

        // Get Sensor Manager
        sensorManager = (SensorManager)
                getSystemService(SENSOR_SERVICE);

        // Get Proximity Sensor
        if (sensorManager != null) {
            proximitySensor =
                    sensorManager.getDefaultSensor(
                            Sensor.TYPE_PROXIMITY);
        }

        // Check whether phone has proximity sensor
        if (proximitySensor == null) {

            tvStatus.setText(
                    "This device has NO proximity sensor."
            );

            Toast.makeText(
                    this,
                    "No proximity sensor found",
                    Toast.LENGTH_LONG
            ).show();

        } else {

            tvStatus.setText(
                    "Proximity sensor ready.\n" +
                            "Move your hand near the top of the phone."
            );
        }
    }

    @Override
    protected void onResume() {
        super.onResume();

        // Start listening to proximity sensor
        if (proximitySensor != null) {

            sensorManager.registerListener(
                    this,
                    proximitySensor,
                    SensorManager.SENSOR_DELAY_NORMAL
            );
        }
    }

    @Override
    protected void onPause() {
        super.onPause();

        // Stop listening when app goes to background
        if (sensorManager != null) {
            sensorManager.unregisterListener(this);
        }
    }

    @Override
    public void onSensorChanged(SensorEvent event) {

        // Check proximity sensor
        if (event.sensor.getType() ==
                Sensor.TYPE_PROXIMITY) {

            float distance = event.values[0];

            float maxRange =
                    proximitySensor.getMaximumRange();

            // Object is near
            if (distance < maxRange) {

                tvStatus.setText(
                        "Object is NEAR\n" +
                                "Distance: " +
                                distance +
                                " cm"
                );

                getWindow()
                        .getDecorView()
                        .setBackgroundColor(
                                getResources().getColor(
                                        android.R.color.holo_red_dark
                                )
                        );

            }

            // Object is far
            else {

                tvStatus.setText(
                        "Object is FAR\n" +
                                "Distance: " +
                                distance +
                                " cm"
                );

                getWindow()
                        .getDecorView()
                        .setBackgroundColor(
                                getResources().getColor(
                                        android.R.color.holo_green_dark
                                )
                        );
            }
        }
    }

    @Override
    public void onAccuracyChanged(
            Sensor sensor,
            int accuracy) {

        // Not required
    }
}

activity_main.xml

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
        android:text="Proximity Sensor"
        android:textSize="28sp"
        android:textStyle="bold"
        android:layout_marginBottom="40dp"/>

    <TextView
        android:id="@+id/tvStatus"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Waiting for sensor data..."
        android:textSize="22sp"
        android:gravity="center"/>

</LinearLayout>

## OUTPUT



<img width="267" height="582" alt="image" src="https://github.com/user-attachments/assets/05cf30d9-18b1-4eea-abb7-630d2940c612" />
<img width="266" height="577" alt="image" src="https://github.com/user-attachments/assets/f31b8626-945f-4b26-9772-a48aad1242b4" />




## RESULT
Thus a Simple Android Application to display the details of proximity sensor using sensor manager in Android Studio is developed and executed successfully.
