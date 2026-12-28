# mango_rtl
RTL SDR via TCP in mango router

### install rtl tools

    cat /etc/glversion
    cat /etc/openwrt_release
    ping -c 3 openwrt.org
    opkg update
    df -h /overlay
    opkg install rtl-sdr

### create service to start rtl service automatically

    cat > /etc/init.d/rtltcp <<'EOF'
    #!/bin/sh /etc/rc.common
    START=99
    USE_PROCD=1
    start_service() {
        procd_open_instance
        procd_set_param command /usr/bin/rtl_tcp -a 0.0.0.0 -p 1234 -s 1024000
        procd_set_param respawn 3600 5 0
        procd_close_instance
    }
    EOF
    chmod +x /etc/init.d/rtltcp
    /etc/init.d/rtltcp enable
    /etc/init.d/rtltcp start

### allow port 1234

    uci add firewall rule
    uci set firewall.@rule[-1].name='rtl_tcp'
    uci set firewall.@rule[-1].src='wan'
    uci set firewall.@rule[-1].proto='tcp'
    uci set firewall.@rule[-1].dest_port='1234'
    uci set firewall.@rule[-1].target='ACCEPT'
    uci commit firewall
    /etc/init.d/firewall restart

### allow ssh from home network

    uci add firewall rule
    uci set firewall.@rule[-1].name='ssh_home'
    uci set firewall.@rule[-1].src='wan'
    uci set firewall.@rule[-1].src_ip='192.168.1.0/24'
    uci set firewall.@rule[-1].proto='tcp'
    uci set firewall.@rule[-1].dest_port='22'
    uci set firewall.@rule[-1].target='ACCEPT'
    uci commit firewall
    /etc/init.d/firewall restart


### show temperature

    iwpriv ra0 stat | grep CurrentTemperature


# Software

    https://github.com/KejPi/AbracaDABra
    https://www.sdrpp.org/
