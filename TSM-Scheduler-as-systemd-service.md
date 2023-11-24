IBM suggests to run the backup using the `` mode and the _client acceptor daemon (dsmcad)_ for automation of backup.

Well, due to some reasons you may to use the classical `promted` mode and start the dsm scheduler instead of the `dsmcad`.

You can do this on three ways:
1) start the dsmc using cron
  ```bash
  echo "<m> <h> <dom> <M> <dow> dsmc sched" > dsmsched.cron
  crontab dsmsched.cron
  ```
2) build an init.d script <BR>
  skipped as approach is deprecated

3) build a systemd service:
  ```bash
  # create service file
  echo "[Unit]"                                               >  /etc/systemd/system/dsmsched.service
  echo "Description=TSM Scheduler Service"                    >> /etc/systemd/system/dsmsched.service
  echo "After=network.target"                                 >> /etc/systemd/system/dsmsched.service
  echo ""                                                     >> /etc/systemd/system/dsmsched.service
  echo "[Service]"              l                             >> /etc/systemd/system/dsmsched.service
  echo "ExecStart=/opt/tivoli/tsm/client/ba/bin/dsmc sched"   >> /etc/systemd/system/dsmsched.service
  echo "Type=simple"                                          >> /etc/systemd/system/dsmsched.service
  echo ""                                                     >> /etc/systemd/system/dsmsched.service
  echo "[Install]"                                            >> /etc/systemd/system/dsmsched.service
  echo "WantedBy=default.target"                              >> /etc/systemd/system/dsmsched.service

  # reload systctl daemon
  systemctl daemon-reload

  # enable + start service
  systemctl enable --now dsmsched
  ``` 
  if there are more than one scheduler to start, you should add the `-SErvername=<Name>` option to the start command.