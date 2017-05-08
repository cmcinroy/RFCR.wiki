# Running
Startup shell script opens:
* the main script (python3 rfcr.py)
* on-screen keyboard
* the audit log (tail -f temp/rfcr.log)
* the bokeh sever process (bokeh serve plot.py)
* a browser window displaying the live bokeh graph (`http://localhost:5006/plot`)
