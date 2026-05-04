# PsExec_Hunt
The PsExec lab is a digital hide-and-seek game. You use Wireshark to track a "bad guy" moving between computers (lateral movement). By filtering for SMB traffic (`smb2.cmd == 3`), you find stolen credentials, identify compromised machines via hidden shares like `ADMIN$`, and map the path the attacker took to sneak through the network.
