    private static String getBroadcastIp() {
        try {
            for (Enumeration<NetworkInterface> niEnum = NetworkInterface.getNetworkInterfaces();
                    niEnum.hasMoreElements(); ) {
                NetworkInterface ni = niEnum.nextElement();
                if (!ni.isLoopback()) {
                    for (InterfaceAddress interfaceAddress : ni.getInterfaceAddresses()) {
                        if (interfaceAddress.getBroadcast() != null) {
                            String ip = interfaceAddress.getBroadcast().toString().substring(1);
                            Log.e(TAG, "NetworkInterface--- ip = " + ip);
                            return ip;
                        }
                    }
                }
            }
        } catch (Exception ex) {
        }
        return null;
    }