RAW=raw.nc
CAL=cal.nc
F=$(RAW) $(CAL)
EXT=png
OPT=-dpi 75

obsfcst2.png:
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

impact.$(EXT):
	verif $(F) -m impact -sp -f $@ $(OPT) -r 0:0.5:10

economic.$(EXT):
	verif $(F) -m economicvalue -f $@ $(OPT) -r 2

reliability.$(EXT):
	verif $(F) -m reliability -f $@ $(OPT) -r 2 -legloc "lower center"

pithist.$(EXT):
	verif $(F) -m pithist -f $@ $(OPT)

roc.$(EXT):
	verif $(F) -m roc -f $@ $(OPT) -r 2

discrimination2.$(EXT):
	verif $(F) -m discrimination -f $@ $(OPT) -r 2

brier2.$(EXT):
	verif $(F) -m bs -f $@ $(OPT)

spread_skill.$(EXT):
	verif $(F) -m spreadskill -f $@ $(OPT) -sp

meteo.$(EXT):
	verif $(CAL) -m meteo -f $@ $(OPT) -l 18700 -d 20161101

mbias.$(EXT):
	verif $(F) -m mbias -f $@ $(OPT)

mbias_week.$(EXT):
	verif $(F) -m mbias -f $@ $(OPT) -x week -xrot 30

corr.$(EXT):
	verif $(F) -m corr -f $@ $(OPT)

colors.$(EXT):
	verif $(F) -m obsfcst -lc red,[0.1,0.1,0.9] -ls *-,s -f $@ $(OPT)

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

map_colors.$(EXT):
	verif $(F) -m mbias -type map -cmap RdBu_r -clim 0,2 -f $@ $(OPT) -fs 12,8

map_basemap.$(EXT):
	verif $(F) -m mbias -type map -maptype sat -clim 0,2 -f $@ $(OPT) -fs 16,8
