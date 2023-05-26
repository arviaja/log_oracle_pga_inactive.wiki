# Welcome to the Detect Inactive Connections on Databases wiki!

## Overview
This tool is based on a troubleshooting session for one of my clients. We have noticed that thousands of inactive connections have clogged up a rather powerful Oracle server. The client applications have been not properly configured to terminate any unused connections to server leaving many connections open even when the client was rebooted. This resulted in an unresponsive server, even though it had enough head-room and available connections. After a tedious troubleshooting session, we eventuall found the root cause: inactive connections which are never closed.

## Purpose
To detect this behaviour, this collection of bash scripts and SQL statements have been compiled to allow Oracle (and potentially later all SQL-based platforms) to detect these open connection, monitor them and trigger alerts.