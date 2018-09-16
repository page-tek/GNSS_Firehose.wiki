# TCPDump

On a Mint 19 system the following command can be used to capture data from the GNSS Firehose:

`sudo tcpdump -i enp2s0 -f ether host 00:01:02:03:04:09 -q -w outfile.pcap`

On the current machine in use this TCPDump was not able to keep up with the data packets coming in.

#Gulp

To be continued....