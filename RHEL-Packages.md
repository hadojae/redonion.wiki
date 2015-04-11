Since many expressed that they were using their own RHEL satellite, this script will not install deps from the redhat repo by default. If you are on RHEL, please install the following packages from whatever repo you are using prior to running the redonion_bootstrap.sh script. During the installation process, things are installed from epel and ntop repositories as well as various other sources. 

##PFRING
`yum -y install numactl-devel svn vim-enhanced wget kernel-headers flex bison gcc gcc-c++ make kernel-devel man man-pages`

##BRO
`yum -y install cmake make gcc gcc-c++ flex bison openssl-devel python-devel swig zlib-devel file-devel geoip-devel sendmail libpcap-devel`

##SURI
`yum -y install libpcap libpcap-devel libnet libnet-devel pcre pcre-devel gcc gcc-c++ automake autoconf screen htop libtool make libyaml libyaml-devel zlib zlib-devel file-devel wget git-core nss-util nss-util-devel nss-devel nspr-devel nspr GeoIP-devel GeoIP python-simplejson python-setuptools python-instant python-distutils-extra` 

##SURI LUA
`yum -y install luarocks cmake lua-devel apr-devel apr-util-devel libapreq2 libapreq2-devel zziplib zziplib-devel `

##Java - Moloch
`yum -y install java-1.7.0-openjdk`