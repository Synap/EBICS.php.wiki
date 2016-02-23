Before trying to solve compatibility issues, make sure that the server is using the right version of EBICS.

This is the purpose of a `HEV` request as it is defined by specifications.

This is not more than a `POST` request of type `text/xml` with this content :

    <?xml version="1.0" encoding="UTF-8"?>
    <ebicsHEVRequest xmlns="http://www.ebics.org/H000">
        <HostID>XXX</HostID>
    </ebicsHEVRequest>

where XXX is your the `HostID` of your host.

The server should answer something like this :

    <?xml version="1.0" encoding="UTF-8"?>
    <ebicsHEVResponse xmlns="http://www.ebics.org/H000" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.ebics.org/H000 http://www.ebics.org/H000/ebics_hev.xsd">
        <SystemReturnCode>
            <ReturnCode>000000</ReturnCode>
            <ReportText>[EBICS_OK] OK</ReportText>
        </SystemReturnCode>
        <VersionNumber ProtocolVersion="H003">02.40</VersionNumber>
    </ebicsHEVResponse>

This sample tells that the server is supporting H003 protocol from EBICS 2.4 specifications.
This also means that it is not supporting H004 from EBICS 2.5.

You can have a try with your own bank by using the script [bin/hev.php](https://github.com/Synap/EBICS.php/blob/45bc1685563d49aff554c8bed47d57450135628b/bin/hev.php) this way : 

    php bin/hev.php <url-of-your-host> <HostID>