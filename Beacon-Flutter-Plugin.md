BeHR project have a feature detecting beacon signal to check in or checkout.

How beacon work with application.

![](https://hqsoftwarelab.com/wp-content/uploads/2019/07/Beacons-1024x576.png)

**Process flow**

* Beacon always stand by all time. It spreads the signal wave depends on we config form admin dashboard by this link [Kontakt.IO](https://panel.kontakt.io/signin)
* Once the device open application and go around the range of beacon device, the application devices will receive the signal.
* Application in native code with detect on event 

How native code works

1. First add `identifier`, `nameSpaceId `, `instanceId ` to `proximityManager` in order to kontack plugin find the beacon in `kontakt_beacon/android/src/main/kotlin/planb/vaifat/kontakt_beacon/KontaktBeaconMethodHandler.kt`

``` kotlin

private fun initProximityManagerListener(eddyStones: ArrayList<BeaconEddystone>) {
        eddyStones.forEach { item ->
            val namespace: IEddystoneNamespace = EddystoneNamespace.Builder()
                    .identifier(item.identifier)
                    .namespace(item.nameSpaceId)
                    .instanceId(item.instanceId)
                    .build()
            eddyStoneNamespaces.add(namespace)
        }
        proximityManager.apply {
            spaces().eddystoneNamespaces(eddyStoneNamespaces)
            setEddystoneListener(eddystoneListener)
        }
}

```

And kontakt event handler in `kontakt_beacon/android/src/main/kotlin/planb/vaifat/kontakt_beacon/KontaktBeaconMethodHandler.kt
`

``` kotlin

class KontaktBeaconMethodHandler(private var proximityManager: ProximityManager, var eddystoneListener: EddystoneListener) : MethodChannel.MethodCallHandler {

    private var eddyStoneNamespaces: ArrayList<IEddystoneNamespace> = ArrayList()

    override fun onMethodCall(call: MethodCall, result: MethodChannel.Result) {
        when (call.method) {

            "startScanningBeacon" -> {
                startScanning()
                result.success("beacon scanning")
            }

            "startMonitoringBeacon" -> {
                val eddyStones: ArrayList<BeaconEddystone> = ArrayList()

                val uniqueId: String  = call.argument<String>("uniqueID").toString()
                val nameSpaceID: String = call.argument<String>("nameSpaceID").toString()
                val instanceID: String = call.argument<String>("instanceID").toString()
                if (nameSpaceID.isNotEmpty() && instanceID.isNotEmpty()) {
                    result.success("instance id $instanceID namespace $nameSpaceID")
                    eddyStones.add(BeaconEddystone(identifier = uniqueId, nameSpaceId = nameSpaceID, instanceId = instanceID))
                    initProximityManagerListener(eddyStones = eddyStones)
                }
            }

            "stopScanningBeacon" -> {
                stopScanning()
            }
            "getPlatformVersion" -> {
                result.success("Android ${Build.VERSION.RELEASE}")
            }
            else -> {
                result.notImplemented()
            }
        }
    }

    private fun startScanning() {
        proximityManager.connect {
            proximityManager.startScanning()
        }
    }

    private fun stopScanning() {
        proximityManager.stopScanning()
    }

    private fun initProximityManagerListener(eddyStones: ArrayList<BeaconEddystone>) {
        eddyStones.forEach { item ->
            val namespace: IEddystoneNamespace = EddystoneNamespace.Builder()
                    .identifier(item.identifier)
                    .namespace(item.nameSpaceId)
                    .instanceId(item.instanceId)
                    .build()
            eddyStoneNamespaces.add(namespace)
        }
        proximityManager.apply {
            spaces().eddystoneNamespaces(eddyStoneNamespaces)
            setEddystoneListener(eddystoneListener)
        }
    }
}

```

* Flutter application get signal from native code and check the status `in range` or `out range`
  