Steps to release BerryNet image

1. Download and install Raspbian to SD card.

    ```
    $ unzip -p 2019-04-08-raspbian-stretch.zip | sudo dd of=/dev/sdc bs=4M conv=fsync
    ```

1. Boot system and install BerryNet.
1. Raspbian configurations.
1. Create BerryNet image.
1. Upload BerryNet image to data hosting (S3).