## Configuration

If you didn't change the configuration, the values are as follow:

| Name | Value |
|------|-------|
| Name | HC-05 |
| Mode | Slave |
| PSWD | 1234 or 0000 |
| Baud Rate | 38400 (AT mode) or 9600 normal mode |

## Wires

The blue  [resistor](Components#resistors) is 100Ω and the other is 200Ω

<img src="https://github.com/iagows/iagows.github.io/blob/master/img/wiki/Bluetooth_wiring.jpg" alt="Bluetooth wiring" width="800"></img>

### Other type

Sometimes there's no "key" pin, so do it like this:

<img src="https://github.com/iagows/iagows.github.io/blob/master/img/wiki/Hc05key.png" alt="Hc05 key" width="500"></img>

## Code

### AT Commands

The LED on the HC-05 should blink at 2-second intervals. This shows that the HC-05 is in AT mode. Run the following code:

``` cpp
void setup() {
  pinMode(9, OUTPUT);
  digitalWrite(9, HIGH);
  Serial.begin(9600);
  Serial.println("Enter AT commands:");
  Serial3.begin(38400);
}
 
void loop() {
  // Keep reading from HC-05 and send to Arduino
  // Serial Monitor
  if (Serial3.available())
    Serial.write(Serial3.read());
 
  // Keep reading from Arduino Serial Monitor
  //  and send to HC-05
  if (Serial.available())
    Serial3.write(Serial.read());
}
```

Compile and upload the code. In the first time you have to configure it. Open the serial monitor set 9600 and Both NL & CR and test:

| Command    | Response          | Parameter | ?     |
|------------|:-----------------:|-----------|-------|
| AT         | OK                | None      | Test  |
| AT+RESET   | OK                | None      | Reset |
| AT+VERSION | +VERSION: <value> | None      | Returns the software version |
| AT+ORGL    | Ok                | None      | Restore to defaults          |
| AT+ADDR?   | +ADDR: <value>    | None	     | Bluetooth address            |
| AT+NAME?   | +NAME: <value> or OK/FAIL | None     | Device name              |
| AT+NAME=<value>  | OK          | the new name     | Sets the device name     |
| AT+PSWD?         | +PSWD: <value> or OK | None    | Device password          |
| AT+PSWD= <value> | OK          | the new password | Sets the device password |
| AT+UART?   | +UART: <value1><value2><value3> | None | Device baud rate       |
| AT+UART=<value1><value2><value3> | OK | Value1 = the new device baud rate (4800 9600 19200 38400 57600 115200 23400 460800 921600 1382400), Value2 = stop bit (0: 1 bit, 1: 2 bits), Value3 = parity bit (0: none, 1: odd, 2: even) | Sets the device baud rate, stop bit and parity bit |

## Usage

### Wiring
<img src="https://github.com/iagows/iagows.github.io/blob/master/img/wiki/Bluetooth_wiring2.jpg" alt="Bluetooth wiring" width="800"></img>

The signal from [Arduino](arduino) is 5V, but this module accepts 3.3V. [Dividing the voltage](Circuits#voltage-divider-circuit)

### Code

#### Arduino

``` cpp
#include <SoftwareSerial.h>
 
//https://www.arduino.cc/en/Reference/SoftwareSerial
// 10 - rx e 9 - tx
SoftwareSerial serial(10, 9);
 
// utilizada para armazenar dados vindos do Android
String data = "";
// debug
int led = 13;
 
/* Nosso setup inclui a inicialização do objeto SoftwareSerial,
    com uma baud rate de 9600 bps. A definição do pino do led
    como saída e um delay de 2 segundos, só para garantir que
    o módulo HC-06 iniciou direitinho.
*/
void setup() {
  Serial.begin(9600);
  serial.begin(38400);
  pinMode(led, OUTPUT);
  digitalWrite(led, LOW);
  delay(1500);
  Serial.println("Begin");
}
 
// Vamos pelo loop passo a passo.
void loop() {
  // No início de cada loop, verificamos se há algo no buffer
  // da nossa serial. Se houver bytes disponíveis, significa
  // que o Android enviou algo, então faremos a leitura do
  // novo caractere e adicionamos ao final da string data.
 
  if (serial.available() > 0) {
    data = serial.readString();
  }
 
  if (data != "") {
    Serial.print("Data: ");
    Serial.println(data);
  }
 
  if (data == "on") {
    digitalWrite(led, HIGH);
  } else if (data == "off") {
    digitalWrite(led, LOW);
  } else if (data != "") {
    serial.print(data);
  }
  data = "";
}
```

#### Java

##### MainActivity.java

``` java
package com.iaspp.androidbluetooth;
 
import android.Manifest;
import android.bluetooth.BluetoothAdapter;
import android.bluetooth.BluetoothDevice;
import android.content.BroadcastReceiver;
import android.content.Context;
import android.content.Intent;
import android.content.IntentFilter;
import android.content.pm.PackageManager;
import android.os.Build;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import android.widget.Toast;
 
//http://www.decom.ufop.br/imobilis/tutorial-android-comunicacao-bluetooth/
public class MainActivity extends AppCompatActivity {
 
    private BluetoothAdapter adapter;
    private String nomeDoDispositivo;
    private final int REQUEST_ENABLE_BT = 1; // Código padrão para o requerimento em tempo de execução
    private ConexaoBluetooth conexao;
    private IntentFilter intentFilter = null;
    private final String[] permissionsLocation = {Manifest.permission.ACCESS_COARSE_LOCATION, Manifest.permission.ACCESS_FINE_LOCATION};
    private final int REQUEST_LOCATION_ID = 0;
 
    private EditText et_deviceName;
 
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
 
        this.et_deviceName = findViewById(R.id.et_device_name);
 
        Button bt_locate = findViewById(R.id.bt_locate);
        bt_locate.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                begin();
            }
        });
    }
 
    private void begin() {
        while (true) {
            if (intentFilter != null) {
                break;
            }
            intentFilter = new IntentFilter();
            intentFilter.addAction(BluetoothDevice.ACTION_FOUND);
            intentFilter.addCategory(Intent.CATEGORY_DEFAULT);
            registerReceiver(receiver, intentFilter);
            break;
        }
 
        adapter = BluetoothAdapter.getDefaultAdapter();
        enableBluetooth();
    }
 
    private final BroadcastReceiver receiver = new BroadcastReceiver() {
        @Override
        public void onReceive(Context context, Intent intent) {
            String action = intent.getAction();
 
            //achou um dispositivo:
            if (BluetoothDevice.ACTION_FOUND.equals(action)) {
                BluetoothDevice device = intent.getParcelableExtra(BluetoothDevice.EXTRA_DEVICE);
                showMessage("BT: " + device.getName());
                try {
                    if (device.getName().trim().equals(nomeDoDispositivo)) {
                        conexao = ConexaoBluetooth.getInstance(device, true);
                        if (conexao.isConnected()) {
                            showMessage("Conectado a: " + device.getName());
                            changeActivity();
                        }
                    }
                } catch (Exception e) {
                    e.printStackTrace();
                }
            }
        }
    };
 
    private void changeActivity() {
        Intent i = new Intent(this, DataReceiver.class);
        startActivity(i);
    }
 
    private void enableBluetooth() {
        if (!adapter.isEnabled()) {
            Intent turnOn = new Intent(BluetoothAdapter.ACTION_REQUEST_ENABLE);
            startActivityForResult(turnOn, REQUEST_ENABLE_BT);
            showMessage("Bluetooth ligado");
        } else {
            lookFor();
        }
 
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
            if (checkSelfPermission(Manifest.permission.ACCESS_FINE_LOCATION) != PackageManager.PERMISSION_GRANTED) {
                requestPermissions(permissionsLocation, REQUEST_LOCATION_ID);
            }
        }
    }
 
    private void lookFor() {
        if (et_deviceName.getText().toString().trim().isEmpty()) {
            showMessage("Digite um nome para o dispositivo");
        } else {
            nomeDoDispositivo = et_deviceName.getText().toString().trim();
            showMessage("Buscando por: " + nomeDoDispositivo);
            adapter.startDiscovery();
        }
    }
 
    private void showMessage(String txt) {
        TextView log = this.findViewById(R.id.tv_log);
        log.setText(log.getText() + "\n" + txt);
    }
}
```

##### DataReceiver

``` java
package com.iaspp.androidbluetooth;
 
import android.bluetooth.BluetoothSocket;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import android.widget.Toast;
 
import java.io.BufferedReader;
import java.io.DataOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
 
public class DataReceiver extends AppCompatActivity {
    private BluetoothSocket socket;
    private OutputStream os;
    private InputStream is;
    private Thread workerThread;
    private volatile boolean stopWorker;
 
    private ConexaoBluetooth connection = ConexaoBluetooth.getInstance(null, false);
 
    private EditText tf_send;
    private Button bt_send;
    private Button bt_clear;
    private TextView tv_log;
 
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_data_receiver);
 
        tf_send = findViewById(R.id.tf_send);
        bt_send = findViewById(R.id.bt_send);
        bt_clear = findViewById(R.id.bt_clear);
        tv_log = findViewById(R.id.tv_log);
 
        socket = connection.getConnection();
 
        try {
            os = socket.getOutputStream();
            is = socket.getInputStream();
 
            showMessage("Aguardando dados do bluetooth");
            beginListeningForData();
        } catch (IOException io) {
            io.printStackTrace();
        }
 
        bt_clear.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                tv_log.setText("Log:");
            }
        });
 
        bt_send.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                String text = tf_send.getText().toString().trim();
                if (!text.isEmpty()) {
                    try {
                        showMessage("Enviando: " + text);
                        os.write(text.getBytes());
                    } catch (IOException io) {
                        io.printStackTrace();
                    }
 
                }
            }
        });
    }
 
    private void beginListeningForData() {
        final BufferedReader reader = connection.getBufferedReader();
 
        stopWorker = false;
        workerThread = new Thread(new Runnable() {
            @Override
            public void run() {
                while (!Thread.currentThread().isInterrupted() && !stopWorker) {
                    try {
                        String info = reader.readLine();//recebe os dados
 
                        showMessage("Mensagem recebida: " + info);
                    } catch (IOException io) {
                        stopWorker = true;
                    }
                }
            }
        });
 
        workerThread.start();
    }
 
    private void showMessage(String txt) {
        tv_log.setText(tv_log.getText() + "\n" + txt);
    }
}
```

##### ConexaoBluetooth

``` java
package com.iaspp.androidbluetooth;
 
import android.bluetooth.BluetoothAdapter;
import android.bluetooth.BluetoothDevice;
import android.bluetooth.BluetoothSocket;
import android.util.Log;
 
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.util.UUID;
 
public class ConexaoBluetooth {
    private static ConexaoBluetooth conexao;
    private final BluetoothAdapter btAdapter = BluetoothAdapter.getDefaultAdapter();
    private BluetoothDevice btDevice;
    private final BluetoothSocket btSocket;
    private BufferedReader br = null;
    private final UUID activeUUID = UUID.fromString("00001101-0000-1000-8000-00805F9B34FB"); //padrão da porta serial
 
    public BufferedReader getBufferedReader() {
        return br;
    }
 
    private ConexaoBluetooth(BluetoothDevice device) {
        btDevice = device;
        BluetoothSocket temp = null;
        try {
            temp = btDevice.createInsecureRfcommSocketToServiceRecord(activeUUID);
        } catch (IOException io) {
            Log.i("LOG", "Erro de IO");
        }
 
        btSocket = temp;
 
        if (btAdapter.isDiscovering()) {
            btAdapter.cancelDiscovery();
        }
 
        try {
            InputStream is = null;
            InputStreamReader isr = null;
            btSocket.connect();
            is = btSocket.getInputStream();
            isr = new InputStreamReader(is);
            br = new BufferedReader(isr);
        } catch (IOException IO) {
            //isConnected = false;
            return;
        }
    }
 
    public static ConexaoBluetooth getInstance(BluetoothDevice d, boolean subrescrever) {
        if (conexao == null) {
            conexao = new ConexaoBluetooth(d);
        } else if (subrescrever) {
            conexao = new ConexaoBluetooth(d);
            Log.i("ConexaoBluetooth", "Sobrescreveu a conexão");
        }
        return conexao;
    }
 
    public boolean isConnected() {
        return btAdapter.isEnabled();
    }
 
    public BluetoothSocket getConnection(){
        return btSocket;
    }
 
    public boolean finish() {
        try {
            btSocket.close();
            return true;
        } catch (IOException io) {
            return false;
        }
    }
}
```

##### Manifest

``` xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.iaspp.androidbluetooth">
 
    <uses-permission android:name="android.permission.BLUETOOTH" />
    <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
 
    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">
        <activity android:name=".DataReceiver"></activity>
        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
 
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
 
</manifest>
```

##### Layouts

###### activity_main

``` xml
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">
 
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical" >
 
        <LinearLayout
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:orientation="horizontal">
 
            <EditText
                android:id="@+id/et_device_name"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_weight="1"
                android:ems="10"
                android:hint="@string/device_name"
                android:inputType="textPersonName"
                android:text="@string/iaspp" />
 
            <Button
                android:id="@+id/bt_locate"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_weight="1"
                android:text="@string/find_device" />
        </LinearLayout>
 
        <TextView
            android:id="@+id/tv_log"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="@string/log" />
 
    </LinearLayout>
 
 
</ScrollView>
```

###### activity_data_receiver

``` xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    tools:context=".DataReceiver">
 
 
    <TextView
        android:id="@+id/tv_connected"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="@string/connected" />
 
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal">
 
        <EditText
            android:id="@+id/tf_send"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:ems="10"
            android:hint="@string/send_hint"
            android:inputType="textPersonName" />
 
        <Button
            android:id="@+id/bt_send"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:text="@string/bt_send" />
    </LinearLayout>
 
    <Button
        android:id="@+id/bt_clear"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="@string/bt_clear" />
 
    <TextView
        android:id="@+id/tv_log"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="@string/log" />
 
</LinearLayout>
```

##### strings

``` xml
<resources>
    <string name="app_name">Bluetooth finder</string>
    <string name="device_name">Device name</string>
    <string name="find_device">Locate</string>
    <string name="log" translatable="false">Log:</string>
    <string name="iaspp" translatable="false">iaspp</string>
    <string name="connected">Connected</string>
    <string name="send_hint">Send a message</string>
    <string name="bt_send">Send</string>
    <string name="bt_clear">Clear log</string>
</resources>
```
```