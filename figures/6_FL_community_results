from pathlib import Path
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from matplotlib.colors import TwoSlopeNorm
from matplotlib.patches import Patch
root=Path(__file__).resolve().parent
raw=pd.read_csv(next(root.glob('merged*ASVtable*')),index_col=0)
tax=pd.read_csv(next(root.glob('merged*taxa*')),index_col=0).loc[raw.index]
m=pd.read_csv(next(root.glob('merged*metadata*')),index_col=0).loc[raw.columns]
assert raw.notna().all().all() and (raw>=0).all().all() and (raw.sum()>0).all()
a=raw.div(raw.sum(axis=0),axis=1)
assert np.allclose(a.sum(),1,atol=1e-12)
print('Normalized sample sums:',a.sum().min(),a.sum().max(), 'n=',a.shape[1])
m=m[m.Water.isin(['Euphotic','Mesopelagic']) & m.Treatment.isin(['Control','Deep Particles','Surface Particles'])]
keys=['Experiment','Water','Treatment']; g=a[m.index].T.join(m[keys+['Fraction','Timepoint']]).groupby(keys+['Fraction','Timepoint']).mean()
groups=sorted(set(g.index.droplevel(['Fraction','Timepoint'])),key=lambda k:(k[1]!='Euphotic',k[0],k[2]))
short={'Control':'Control','Deep Particles':'Deep','Surface Particles':'Shallow'}
water_label={'Euphotic':'Surface','Mesopelagic':'Meso'}
experiment_label={'PR':'July','PR2':'March','PR3':'May'}
def label(k):return f'{experiment_label[k[0]]} {water_label[k[1]]} · {short[k[2]]}'
def get(k,f,t):return g.loc[(*k,f,t)] if (*k,f,t) in g.index else pd.Series(np.nan,index=a.index)
masks={'SAR11':tax.Order.eq('SAR11 clade'),'SAR86':tax.Family.eq('SAR86 clade'),'SAR11 Ia':tax.Genus.eq('Clade Ia'),'SAR11 Ib':tax.Genus.eq('Clade Ib'),'SAR11 II':tax.Family.eq('Clade II'),'SAR116':tax.Family.eq('SAR116 clade'),'AEGEAN-169':tax.Family.eq('AEGEAN-169 marine group'),'Flavobacteriaceae':tax.Family.eq('Flavobacteriaceae'),'Pseudoalteromonas':tax.Genus.eq('Pseudoalteromonas'),'Aurantivirga':tax.Genus.eq('Aurantivirga'),'Umboniibacter':tax.Genus.eq('Umboniibacter'),'Tenacibaculum':tax.Genus.eq('Tenacibaculum')}
classes=['FL-enriched','Both','PA-enriched','Initially rare']; colors=['#0a9396','#e9d8a6','#ae2012','#B8BDC2']; rows=[]; heat=[]; cs=[]; ds=[]
for k in groups:
 if k[2]=='Control':continue
 ctrl=(*k[:2],'Control'); fl0=get(k,'0.2um','T0'); pa0=get(k,'3um','T0'); change=get(k,'0.2um','TF')-fl0; adj=change-(get(ctrl,'0.2um','TF')-get(ctrl,'0.2um','T0'))
 ratio=np.log2((pa0+.0001)/(fl0+.0001)); cl=pd.Series(np.select([pd.concat([fl0,pa0],axis=1).max(axis=1)<.0005,ratio>=1,ratio<=-1],['Initially rare','PA-enriched','FL-enriched'],default='Both'),index=a.index); cl[fl0.isna()|pa0.isna()]='Missing'
 z=pd.DataFrame({'FL0':fl0,'PA0':pa0,'FLTF':get(k,'0.2um','TF'),'FL_raw':change,'FL_adj':adj,'initial_class':cl}); z[keys]=k; rows.append(z)
 if adj.notna().all():
  heat.append((k,[adj[v].sum()*100 for n,v in masks.items() if n!='SAR11']))
  r=adj.ge(.005)&cl.ne('Missing'); sums=adj[r].groupby(cl[r]).sum().reindex(classes,fill_value=0)*100; cs.append((k,sums))
  if k[:2]==('PR2','Mesopelagic'):
   for n in ['Pseudoalteromonas','Aurantivirga','Umboniibacter','Tenacibaculum']:
    sel=r&masks[n]; ds.append((k,n,adj[sel].groupby(cl[sel]).sum().reindex(classes,fill_value=0)*100))
 else:
  heat.append((k,[change[v].sum()*100 for n,v in masks.items() if n!='SAR11']))
plt.rcParams.update({'font.family':'sans-serif','font.sans-serif':['Arial','Liberation Sans','DejaVu Sans'],'font.size':18,'axes.titlesize':20,'axes.labelsize':18,'xtick.labelsize':18,'ytick.labelsize':18,'legend.fontsize':18,'svg.fonttype':'none','axes.spines.top':False,'axes.spines.right':False})
fig=plt.figure(figsize=(23,16),layout='constrained'); outer=fig.add_gridspec(2,1,height_ratios=[1,1.25]); gs=outer[0].subgridspec(1,2); bottom=outer[1].subgridspec(1,3,width_ratios=[1.35,1,.85]); sub=gs[0,0].subgridspec(2,1)
for i,n in enumerate(['SAR11','SAR86']):
 ax=fig.add_subplot(sub[i]); x=np.arange(len(groups))
 for j,t in enumerate(['T0','TF']):
  for p,k in zip(x+(j-.5)*.36,groups):
   sel=(m.Experiment==k[0])&(m.Water==k[1])&(m.Treatment==k[2])&(m.Fraction=='0.2um')&(m.Timepoint==t); v=a.loc[masks[n],m.index[sel]].sum()*100
   ax.bar(p,v.mean(),.33,color=['#bcbcbc','#000000'][j],label=t if p==x[0]+(j-.5)*.36 else None); ax.scatter(p+np.linspace(-.045,.045,len(v)),v,s=10,c=['black','white'][j],edgecolors='black',linewidths=.4,zorder=3)
 ax.set_ylabel(n+' (%)'); ax.set_xticks(x,[label(k) for k in groups] if i else ['']*len(x),rotation=65,ha='right'); ax.axvline(sum(k[1]=='Euphotic' for k in groups)-.5,c='.6',lw=.8); ax.set_xlim(-.6,len(x)-.4)
 if not i:ax.set_title('A  |  Dominant oligotrophs',loc='left',fontweight='bold');ax.legend(frameon=False,ncol=2)
ax=fig.add_subplot(gs[0,1]); mat=np.array([v for k,v in heat]); lim=np.abs(mat).max(); im=ax.imshow(mat,cmap='RdBu',norm=TwoSlopeNorm(vmin=-lim,vcenter=0,vmax=lim),aspect='auto'); ax.set_xticks(range(mat.shape[1]),[n for n in masks if n!='SAR11'],rotation=55,ha='right');ax.set_yticks(range(len(heat)),[label(k)+(' *' if k[0]=='PR3' else '') for k,v in heat]);ax.set_title('B  |  Lineage responses',loc='left',fontweight='bold');fig.colorbar(im,ax=ax,label='Change (percentage points)',shrink=.8)
for i,(k,v) in enumerate(heat):
 if k[0]=='PR3':ax.add_patch(plt.Rectangle((-.5,i-.5),mat.shape[1],1,fill=False,edgecolor='black',linestyle='--',lw=1.2))
 for j,n in enumerate(v):ax.text(j,i,f'{n:.1f}',ha='center',va='center',fontsize=18,color='white' if abs(n)>lim*.6 else 'black')
ax.set_xlabel('* May: raw change; all others: control-adjusted')
ax=fig.add_subplot(bottom[0,2]);
for i,(k,v) in enumerate(cs):
 p=v/v.sum()*100; left=0
 for n,c in zip(classes,colors):
  ax.barh(i,p[n],left=left,color=c,height=.72);left+=p[n]
ax.set_yticks(range(len(cs)),[label(k) for k,v in cs]);ax.invert_yaxis();ax.set_xlim(0,100);ax.set_xlabel('Share of positive response (%)');ax.set_title('E  |  FL responder associations',loc='left',fontweight='bold');ax.legend(handles=[Patch(color=c,label=n) for n,c in zip(classes,colors)],loc='upper center',bbox_to_anchor=(.5,-.15),ncol=2,frameon=False)
# C: one scatterplot; retain ASV-treatment observations with mean FL TF > 0.5%.
allz=pd.concat(rows)
z=allz[allz.FL_adj.notna() & allz.FL0.notna() & allz.PA0.notna() & (allz.FLTF>.005)].copy()
names=[n for n in masks if n!='SAR11']
ax=fig.add_subplot(bottom[0,0]); lo=.01; hi=100; xx=np.geomspace(lo,hi,300)
ax.set(xscale='log',yscale='log',xlim=(lo,hi),ylim=(lo,hi),xlabel='Initial FL relative abundance (%) + 0.01',ylabel='Initial PA relative abundance (%) + 0.01')
ax.fill_between(xx,np.maximum(xx/2,lo),np.minimum(2*xx,hi),color=colors[1],alpha=.12)
ax.fill_between(xx,np.minimum(2*xx,hi),hi,color=colors[2],alpha=.12)
ax.fill_between(xx,lo,np.maximum(xx/2,lo),color=colors[0],alpha=.12)
ax.fill_between([lo,.06],lo,.06,color=colors[3],alpha=1,zorder=1.5)
ax.plot(xx,xx,c='.6',lw=.7);ax.plot(xx,2*xx,c='.5',ls='--',lw=.8);ax.plot(xx,xx/2,c='.5',ls='--',lw=.8)
# Assign named genera first so nested Flavobacteriaceae points are not duplicated.
order=[n for n in names if n!='Flavobacteriaceae']+['Flavobacteriaceae']; used=np.zeros(len(z),dtype=bool)
markers=['o','s','^','D','v','P','X','<','>','h','*']; palette=['#355C9A','#168A92','#7355A3','#C47C26','#9C456A','#526D35','#B34C36','#537C9B','#8A643F','#D19B46','#497C67']
summary=[]; plotted=[]
for i,n in enumerate(order):
 sel=masks[n].reindex(z.index).to_numpy() & ~used; used|=sel; q=z.iloc[np.flatnonzero(sel)].copy(); q['Lineage']=n; plotted.append(q)
 ax.scatter(q.FL0*100+.01,q.PA0*100+.01,s=90,marker=markers[i],color=palette[i],edgecolors='white',linewidths=.65,alpha=.9,label=n if n!='Flavobacteriaceae' else 'Other Flavobacteriaceae')
 summary.append(q.initial_class.value_counts().reindex(classes,fill_value=0).rename(n))
ax.text(.016,25,'PA-enriched',color=colors[2],fontsize=18);ax.text(3,.018,'FL-enriched',color=colors[0],fontsize=18);ax.text(.012,.043,'Rare',fontsize=18,color='#333333');ax.text(2,2.8,'Both',rotation=40,fontsize=18,color='#74684a')
ax.set_aspect('equal');ax.set_title('C  |  Initial association of dominant ASVs',loc='left',fontweight='bold');ax.legend(loc='upper center',bbox_to_anchor=(.5,-.13),ncol=2,frameon=False,fontsize=18)
# D: summarize exactly the ASV-treatment observations plotted in C.
ax=fig.add_subplot(bottom[0,1]); counts=pd.DataFrame(summary).reindex(names)
for i,(n,v) in enumerate(counts.iterrows()):
 total=v.sum(); left=0
 for cat,c in zip(classes,colors):
  width=100*v[cat]/total if total else 0
  ax.barh(i,width,left=left,color=c,height=.72)
  left+=width
 ax.text(101,i,f'n = {total}',va='center',fontsize=18)
ax.set_yticks(range(len(counts)),['Other Flavobacteriaceae' if n=='Flavobacteriaceae' else n for n in counts.index]); ax.invert_yaxis(); ax.set_xlim(0,118); ax.set_xticks(np.arange(0,101,20)); ax.set_xlabel('ASV–treatment observations (%)'); ax.set_title('D  |  Lifestyle classifications',loc='left',fontweight='bold'); ax.legend(handles=[Patch(color=c,label=n) for n,c in zip(classes,colors)],loc='upper center',bbox_to_anchor=(.5,-.12),ncol=2,frameon=False)
for ext in ['png','svg']:fig.savefig(root/f'free_living_lifestyle_months.{ext}',dpi=300)
pd.DataFrame(summary).to_csv(root/'dominant_lifestyle_counts.csv');pd.concat(plotted).to_csv(root/'dominant_lifestyle_points.csv')
