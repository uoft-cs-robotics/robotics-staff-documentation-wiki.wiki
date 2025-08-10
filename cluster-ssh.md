### example of cluster ssh files. IPs might be outdated


contents of ~/.clusterssh/clusters file: 

#rvl
#port 2233
rvl_normal ruthrash@142.1.44.157 ruthrash@142.1.44.163 ruthrash@142.1.44.86 ruthrash@142.1.44.49 ruthrash@142.1.44.55 ruthrash@142.1.44.47 ruthrash@142.1.44.45 ruthrash@142.1.44.34 ruthrash@142.1.44.48 ruthrash@142.1.44.43 

#port 2223 
rvl_two ruthrash@142.1.44.9 ruthrash@142.1.44.141 

#port 22 
rvl_3033 ruthrash@142.1.46.249

#tisl 
tisl  igor@142.1.44.28   igor@142.1.44.64  igor@142.1.44.33  igor@142.1.44.75 igor@142.1.44.65 igor@142.1.44.52 igor@142.1.46.136 igor@142.1.44.119

#crl  
crl  crladmin@142.1.46.209 crladmin @142.1.44.150

eg: cssh rvl_normal --port 2233