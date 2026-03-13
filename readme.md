run training with this for training logs
unset DIAG_RANDOM_BATCH
unset DIAG_TIMING
python -u train.py 2>&1 | tee train.log

then run plot_live.py for live plotting to loss_plot.png