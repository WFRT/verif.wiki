RAW=IFS.nc
CAL=MEPS.nc
F=$(RAW) $(CAL)
EXT=png
OPT=-dpi 75
THRESHOLD=5
THRESHOLD=10.8

run_all_plots.sh:
	grep png ../* | cut -d':' -f2 | grep images | cut -d'/' -f2 | cut -d']' -f 1 | cut -d')' -f 1| sort | uniq > $@
	echo "Run 'for target in \`cat run_all_plots.sh\`; do make -B \$target; done'"


obsfcst2.$(EXT):
	verif $(F) -m obsfcst -f $@

hit.$(EXT):
	verif $(F) -m hit -f $@ $(OPT)

ets.$(EXT):
	verif $(F) -m ets -f $@ $(OPT)

threat.$(EXT):
	verif $(F) -m threat -f $@ $(OPT)

threat2.$(EXT):
	verif $(F) -m threat -f $@ $(OPT) -r 0:30 -x leadtime

mae.$(EXT):
	verif $(F) -m mae -f $@ $(OPT)

threat_within.$(EXT):
	verif $(F) -m threat -f $@ $(OPT) -r 0:5:30 -b within

taylor.$(EXT):
	verif $(F) -m taylor -f $@ -dpi 100

scatterplot.$(EXT):
	verif $(RAW) -m scatter -f $@ $(OPT)

qq.$(EXT):
	verif $(F) -m qq -sp -f $@ $(OPT)

cond.$(EXT):
	verif $(F) -m cond -sp -f $@ $(OPT) -r 0:10,12:2:20,25,30

economic.$(EXT):
	verif $(F) -m economicvalue -f $@ $(OPT) -r $(THRESHOLD)

reliability.$(EXT):
	verif $(F) -m reliability -f $@ $(OPT) -r $(THRESHOLD) -legloc "lower center"

invreliability.$(EXT):
	verif $(F) -m invreliability -f $@ $(OPT) -q 0.9 -legloc "lower center"

# pithist.$(EXT):
# 	verif $(F) -m pithist -f $@ $(OPT)

roc.$(EXT):
	verif $(F) -m roc -f $@ $(OPT) -r $(THRESHOLD)

discrimination2.$(EXT):
	verif $(F) -m discrimination -f $@ $(OPT) -r $(THRESHOLD)

brier2.$(EXT):
	verif $(F) -m bs -r 0:30 -f $@ $(OPT)

brier_skill_score.$(EXT):
	verif $(F) -m bss -r 0:30 -f $@ $(OPT)

bsdecomp.$(EXT):
	verif $(F) -m bsdecomp -r $(THRESHOLD) -f $@ $(OPT)

murphy.$(EXT):
	verif $(F) -m murphy -r $(THRESHOLD) -f $@ $(OPT)

spread_skill.$(EXT):
	verif $(F) -m spreadskill -f $@ $(OPT) -sp

meteo.$(EXT):
	verif $(CAL) -m meteo -f $@ $(OPT) -l 18700 -d 20211101

bias.$(EXT):
	verif $(F) -m bias -f $@ $(OPT)

mbias.$(EXT):
	verif $(F) -m mbias -f $@ $(OPT)

mbias_week.$(EXT):
	verif $(F) -m mbias -f $@ $(OPT) -x week -xrot 30

mbias_month.$(EXT):
	verif $(F) -m mbias -f $@ $(OPT) -x month -xrot 30

corr.$(EXT):
	verif $(F) -m corr -f $@ $(OPT)

within.$(EXT):
	verif $(F) -m within -r 3 -b above -x leadtime -f $@ $(OPT)

stderror.$(EXT):
	verif $(F) -m stderror -f $@ $(OPT)

colors.$(EXT):
	verif $(F) -m obsfcst -lc red,[0.1,0.1,0.9] -ls -,None -ma "*,s" -f $@ $(OPT)

corr_anomaly.$(EXT):
	verif $(F) -m corr -c clim.nc -f $@ $(OPT)

corr_anomaly2.$(EXT):
	verif $(F) -m corr -C clim.nc -f $@ $(OPT)

threat_anomaly2.$(EXT):
	verif $(F) -m threat -r 0:30 -C clim.nc -f $@ $(OPT)

threat_anomaly3.$(EXT):
	verif $(F) -m threat -r 0:30 -f $@ $(OPT)

map.$(EXT):
	verif $(F) -m obs -type map -f $@ $(OPT) -fs 12,8

map.jpg:
	verif $(RAW) -m obs -type map -f $@ $(OPT) -fs 12,8 -aspect 2 -maptype sat -cmap inferno

map_colors.$(EXT):
	verif $(F) -m mbias -type map -cmap RdBu_r -clim 0,2 -f $@ $(OPT) -fs 12,8

map_basemap.$(EXT):
	verif $(F) -m mbias -type map -maptype sat -clim 0,2 -f $@ $(OPT) -fs 16,8

clim.nc: $(RAW)
	pointpp $(RAW) -m clim -o $@ -loc -lt

annotate_map.$(EXT):
	verif $(RAW) -m mae -type map -a -f $@ $(OPT) -latrange 59,61 -lonrange 5,8 -maptype simple

annotate.$(EXT):
	verif $(F) -m mae -a -f $@ $(OPT)

annotate_af.$(EXT):
	verif $(RAW) -m mae -type map -a -af score,elev -f $@ $(OPT) -latrange 59,61 -lonrange 5,8 -maptype simple

impact.$(EXT):
	verif $(F) -m mae -type impact -f $@ $(OPT) -r 0:25

mapimpact.$(EXT):
	verif $(F) -m mae -type mapimpact -f $@ $(OPT) -maptype simple

rank.$(EXT):
	verif $(F) -m corr -type rank -f $@ $(OPT) -x all -tickfs 10 -titlefs 10

maprank.$(EXT):
	verif $(F) -m corr -type maprank -f $@ $(OPT) -maptype simple

anomcorr0.$(EXT): clim.nc corr.$(EXT)
	verif $(F) -m corr -f anomcorr.$(EXT) $(OPT) -c clim.nc
	convert +append corr.$(EXT) anomcorr.$(EXT) $@

bias_diff.$(EXT):
	verif $(F) -m bias -agg std -f bias0.$(EXT) $(OPT)
	verif $(F) -m diff -agg std -f diff0.$(EXT) $(OPT)
	convert +append bias0.$(EXT) diff0.$(EXT) $@

ratio.$(EXT):
	verif $(F) -m ratio -agg variance -f ratio.$(EXT) $(OPT)

freq2.$(EXT):
	verif $(F) -m freq -f freq2.$(EXT) -r 0,0.00001,1:10 -b =within $(OPT)

timeseries.$(EXT):
	verif $(F) -m timeseries -f timeseries.$(EXT) $(OPT) -d 20251101:20251110 -fs 10,5

timeseries_with_quantiles.$(EXT):
	verif $(RAW) -m timeseries -f timeseries_with_quantiles.$(EXT) $(OPT) -q 0.1,0.9 -d 20251101:20251110 -fs 10,5

aggregate.$(EXT):
	verif $(F) -m mae -T 24 -o 24:48 -Tagg max -f $@ $(OPT)

quantile_score.$(EXT):
	verif $(F) -m quantilescore -q 0.1:0.1:0.9 -x threshold -f $@ $(OPT)

rankhist.$(EXT):
	verif $(F) -m rankhist -f $@ $(OPT) 

fcrps.$(EXT):
	verif $(F) -m fcrps -f $@ $(OPT)

spreadskill.$(EXT):
	verif $(F) -m spreadskill -sp -f $@ $(OPT)

spreadskillratio.$(EXT):
	verif $(F) -m spreadskillratio -f $@ $(OPT)
