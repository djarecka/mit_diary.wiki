datalad add script.py
datalad run "python script.py > out.txt"
#if you want to change out.txt
datalad run --output out.txt "python script.py > {outputs}"
datalad run --output * "python script.py > {outputs"