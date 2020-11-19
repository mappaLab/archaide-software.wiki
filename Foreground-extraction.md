Per far funzionare il codice:
* in `c3d/classification/summary.py` riga 189 sostituire `level=tf.LogMessage.INFO` con `level=tf.compat.v1.LogMessage.INFO`
* in `c3d/appearance2/fg_extract.py` commenta le righe 78-81 e dopo il commento aggiungi `gray = np.copy(img)`
* prima di eseguire il codice: `import compileall` e `compileall.compile_dir('c3d/', force=True)`
* il comando corretto da dare e': `python -m c3d.appearance2.fg_extract img/ --alternate_base extracted_img/ --save_fg  --num_workers 4` dove `img/` e' la cartella dove stanno le immagini che vuoi scontornare e `extracted_img/` e' la cartella che ti crea con i risultati; rispetto a quello che e' scritto nel readme devi aggiungere anche l'opzione `--save_fg` che ti fa salvare le immagini con il risultato della scontornazione.
* Così come è il codice dà l'errore "error: (-5:Bad argument) image must have CV_8UC3 type in function 'cv::grabCut'". Facendo riferimento a questo link https://stackoverflow.com/questions/44601593/opencv-python-type-of-input-image-should-be-cv-8uc3-or-cv-8uc4-in-function-fas, l'errore si risolve aggiungendo la riga 
        img = cv.cvtColor(img, cv.COLOR_GRAY2BGR)
dopo la riga         img = np.uint8(img * 255)
