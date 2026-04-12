<!DOCTYPE html>
<html lang="af">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rugby Stats 3</title>
    <!-- Tailwind CSS vir styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- React en ReactDOM via CDN -->
    <script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <!-- Babel vir JSX in die brauser -->
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;700;900&display=swap');
        body { font-family: 'Inter', sans-serif; }
    </style>
</head>
<body class="bg-slate-50">
    <div id="root"></div>

    <!-- Firebase SDKs -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getFirestore, collection, doc, onSnapshot, addDoc, updateDoc, deleteDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";
        import { getAuth, signInAnonymously, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";

        // NOTA: Vervang hierdie met jou eie Firebase konfigurasie as jy dit buite hierdie omgewing gebruik
        const firebaseConfig = JSON.parse(__firebase_config);
        const app = initializeApp(firebaseConfig);
        const auth = getAuth(app);
        const db = getFirestore(app);
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'rugby-stats-3';

        // Maak Firebase beskikbaar vir die React gedeelte
        window.FB = { db, auth, appId, collection, doc, onSnapshot, addDoc, updateDoc, deleteDoc, signInAnonymously, onAuthStateChanged };
    </script>

    <script type="text/babel">
        const { useState, useEffect, useMemo } = React;

        // Eenvoudige weergawe van Lucide ikone vir die brauser
        const Icon = ({ name, size = 24, className = "" }) => {
            return <i data-lucide={name} className={className} style={{ width: size, height: size }}></i>;
        };

        const TEAMS = {
            POORT: { 
                id: 'poort', 
                name: 'Laerskool Die Poort', 
                color: 'bg-blue-600', 
                text: 'text-blue-600', 
                nickname: 'Blou Treine'
            },
            MAGALIES: { 
                id: 'magalies', 
                name: 'Laerskool Magalieskruin', 
                color: 'bg-green-600', 
                text: 'text-green-600', 
                nickname: 'Groen Masjiene'
            }
        };

        function App() {
            const [selectedTeam, setSelectedTeam] = useState(null);
            const [view, setView] = useState('home');
            const [matches, setMatches] = useState([]);
            const [searchTerm, setSearchTerm] = useState('');
            const [isEditing, setIsEditing] = useState(null);
            const [user, setUser] = useState(null);

            useEffect(() => {
                const { auth, signInAnonymously, onAuthStateChanged } = window.FB;
                signInAnonymously(auth);
                const unsubscribe = onAuthStateChanged(auth, setUser);
                return () => unsubscribe();
            }, []);

            useEffect(() => {
                if (!user || !selectedTeam) return;
                const { db, appId, collection, onSnapshot } = window.FB;
                const matchesRef = collection(db, 'artifacts', appId, 'public', 'data', `matches_${selectedTeam.id}`);
                
                const unsubscribe = onSnapshot(matchesRef, (snapshot) => {
                    const matchData = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
                    matchData.sort((a, b) => new Date(b.date) - new Date(a.date));
                    setMatches(matchData);
                    // Update lucide icons after data load
                    setTimeout(() => lucide.createIcons(), 100);
                });
                return () => unsubscribe();
            }, [user, selectedTeam]);

            useEffect(() => {
                lucide.createIcons();
            }, [view, selectedTeam]);

            const playerStats = useMemo(() => {
                const stats = {};
                matches.forEach(m => {
                    if (!m.scorers || !Array.isArray(m.scorers)) return;
                    m.scorers.forEach(s => {
                        const name = s.name.trim();
                        if (!name) return;
                        if (!stats[name]) stats[name] = { name, tries: 0, totalPoints: 0, matchesPlayed: 0 };
                        stats[name].tries += parseInt(s.tries || 0);
                        stats[name].totalPoints += (parseInt(s.tries || 0) * 5) + parseInt(s.points || 0);
                        stats[name].matchesPlayed += 1;
                    });
                });
                return Object.values(stats).sort((a, b) => b.totalPoints - a.totalPoints);
            }, [matches]);

            const handleSaveMatch = async (matchData) => {
                const { db, appId, collection, addDoc, updateDoc, doc } = window.FB;
                try {
                    if (isEditing) {
                        const docRef = doc(db, 'artifacts', appId, 'public', 'data', `matches_${selectedTeam.id}`, isEditing);
                        await updateDoc(docRef, matchData);
                        setIsEditing(null);
                    } else {
                        const matchesRef = collection(db, 'artifacts', appId, 'public', 'data', `matches_${selectedTeam.id}`);
                        await addDoc(matchesRef, { ...matchData, createdAt: new Date().toISOString() });
                    }
                    setView('history');
                } catch (e) { console.error(e); }
            };

            const handleDeleteMatch = async (id) => {
                if (!confirm('Is jy seker?')) return;
                const { db, appId, doc, deleteDoc } = window.FB;
                await deleteDoc(doc(db, 'artifacts', appId, 'public', 'data', `matches_${selectedTeam.id}`, id));
            };

            if (!selectedTeam) {
                return (
                    <div className="min-h-screen flex flex-col items-center justify-center p-4">
                        <div className="max-w-md w-full text-center space-y-8">
                            <div className="flex flex-col items-center">
                                <div className="bg-white p-6 rounded-full shadow-xl mb-4 text-yellow-500">
                                    <Icon name="trophy" size={48} />
                                </div>
                                <h1 className="text-4xl font-black text-slate-800 tracking-tight">Rugby Stats 3</h1>
                                <p className="text-slate-400 mt-2 font-bold uppercase tracking-widest text-[10px]">Kies jou span</p>
                            </div>
                            <div className="grid gap-4">
                                <button onClick={() => setSelectedTeam(TEAMS.POORT)} className="bg-white p-6 rounded-3xl shadow-lg border-l-8 border-blue-600 flex items-center justify-between group active:scale-95 transition-all">
                                    <div className="text-left"><h2 className="text-xl font-black text-blue-600">DIE POORT</h2><p className="text-slate-400 text-xs font-bold uppercase tracking-wider">Blou Treine (Divan)</p></div>
                                    <Icon name="chevron-right" className="text-blue-600" />
                                </button>
                                <button onClick={() => setSelectedTeam(TEAMS.MAGALIES)} className="bg-white p-6 rounded-3xl shadow-lg border-l-8 border-green-600 flex items-center justify-between group active:scale-95 transition-all">
                                    <div className="text-left"><h2 className="text-xl font-black text-green-600">MAGALIESKRUIN</h2><p className="text-slate-400 text-xs font-bold uppercase tracking-wider">Groen Masjiene (Liam)</p></div>
                                    <Icon name="chevron-right" className="text-green-600" />
                                </button>
                            </div>
                            <p className="text-[10px] text-slate-300 font-black uppercase tracking-[0.3em]">Pretoria • Kameeldrift East</p>
                        </div>
                    </div>
                );
            }

            return (
                <div className="min-h-screen flex flex-col pb-24">
                    <header className={`${selectedTeam.color} text-white p-4 shadow-xl sticky top-0 z-10`}>
                        <div className="flex items-center justify-between max-w-2xl mx-auto">
                            <button onClick={() => setSelectedTeam(null)} className="p-2"><Icon name="home" /></button>
                            <div className="text-center"><h1 className="text-xs font-black uppercase tracking-widest">{selectedTeam.name}</h1><p className="text-[10px] font-bold opacity-70 uppercase">{selectedTeam.nickname}</p></div>
                            <div className="w-10"></div>
                        </div>
                    </header>

                    <main className="flex-1 max-w-2xl w-full mx-auto p-4 overflow-y-auto">
                        {view === 'home' && <Dashboard team={selectedTeam} matches={matches} setView={setView} playerStats={playerStats} />}
                        {view === 'history' && <MatchHistory team={selectedTeam} matches={matches} onEdit={(m) => { setIsEditing(m.id); setView('entry'); }} onDelete={handleDeleteMatch} searchTerm={searchTerm} setSearchTerm={setSearchTerm} />}
                        {view === 'entry' && <MatchEntryForm team={selectedTeam} onSave={handleSaveMatch} onCancel={() => { setView('history'); setIsEditing(null); }} initialData={isEditing ? matches.find(m => m.id === isEditing) : null} />}
                        {view === 'stats' && <StatsTable team={selectedTeam} playerStats={playerStats} />}
                    </main>

                    <nav className="fixed bottom-0 left-0 right-0 bg-white border-t p-4 shadow-2xl z-20">
                        <div className="max-w-2xl mx-auto flex justify-around items-center">
                            <NavBtn active={view === 'home'} onClick={() => setView('home')} icon="home" label="Home" team={selectedTeam} />
                            <NavBtn active={view === 'history'} onClick={() => setView('history')} icon="history" label="Matches" team={selectedTeam} />
                            <button onClick={() => setView('entry')} className={`-mt-12 w-16 h-16 rounded-full shadow-2xl flex items-center justify-center text-white border-4 border-white ${selectedTeam.color}`}><Icon name="plus" size={32} /></button>
                            <NavBtn active={view === 'stats'} onClick={() => setView('stats')} icon="trophy" label="Rankings" team={selectedTeam} />
                            <NavBtn active={false} onClick={() => setSelectedTeam(null)} icon="users" label="Teams" team={selectedTeam} />
                        </div>
                    </nav>
                </div>
            );
        }

        function Dashboard({ team, matches, setView, playerStats }) {
            const lastMatch = matches[0];
            const wins = matches.filter(m => parseInt(m.ourScore) > parseInt(m.opponentScore)).length;
            const topScorer = playerStats[0];

            return (
                <div className="space-y-6">
                    <div className="bg-white rounded-3xl p-8 shadow-sm border border-slate-100 grid grid-cols-3 gap-4">
                        <StatItem val={matches.length} label="Played" color={team.text} />
                        <StatItem val={wins} label="Wins" color="text-green-600" />
                        <StatItem val={matches.length - wins} label="Loss/Draw" color="text-slate-300" />
                    </div>

                    {topScorer && (
                        <div className={`bg-gradient-to-br ${team.id === 'poort' ? 'from-blue-700 to-blue-500' : 'from-green-700 to-green-500'} rounded-[2rem] p-8 text-white shadow-2xl relative overflow-hidden`}>
                            <div className="relative z-10">
                                <p className="text-white/60 text-[10px] font-black uppercase tracking-[0.3em] mb-2">Top Scorer</p>
                                <h3 className="text-4xl font-black tracking-tighter uppercase">{topScorer.name}</h3>
                                <div className="flex gap-4 mt-4">
                                    <span className="bg-white/20 px-4 py-2 rounded-2xl text-xs font-black">{topScorer.totalPoints} PUNTE</span>
                                    <span className="bg-white/20 px-4 py-2 rounded-2xl text-xs font-black">{topScorer.tries} DRIEË</span>
                                </div>
                            </div>
                            <Icon name="award" size={100} className="absolute -right-4 -bottom-4 opacity-10" />
                        </div>
                    )}

                    {lastMatch && (
                        <div className="bg-white rounded-3xl p-8 shadow-sm border border-slate-100">
                            <h3 className="text-[10px] font-black text-slate-400 uppercase tracking-widest mb-6">Latest Result • {lastMatch.date}</h3>
                            <div className="flex items-center justify-between gap-4">
                                <div className="text-center flex-1">
                                    <div className={`w-16 h-16 ${team.color} rounded-2xl mx-auto flex items-center justify-center text-white font-black text-2xl mb-2 shadow-lg`}>{team.id === 'poort' ? 'P' : 'M'}</div>
                                    <p className="text-[10px] font-black text-slate-400 tracking-widest">ONS</p>
                                </div>
                                <div className="text-5xl font-black text-slate-800">{lastMatch.ourScore}<span className="text-slate-200 mx-2">-</span>{lastMatch.opponentScore}</div>
                                <div className="text-center flex-1">
                                    <div className="w-16 h-16 bg-slate-50 border border-slate-100 rounded-2xl mx-auto flex items-center justify-center text-slate-300 font-black text-2xl mb-2 shadow-inner">{lastMatch.opponent?.charAt(0).toUpperCase()}</div>
                                    <p className="text-[10px] font-black text-slate-400 tracking-widest truncate">{lastMatch.opponent}</p>
                                </div>
                            </div>
                        </div>
                    )}
                </div>
            );
        }

        function MatchEntryForm({ team, onSave, onCancel, initialData }) {
            const [formData, setFormData] = useState(initialData || { opponent: '', date: new Date().toISOString().split('T')[0], location: '', ourScore: 0, opponentScore: 0, scorers: [] });
            const [newS, setNewS] = useState({ name: '', tries: 1, points: 0 });

            return (
                <form onSubmit={(e) => { e.preventDefault(); onSave(formData); }} className="bg-white rounded-[2.5rem] p-8 shadow-2xl space-y-8 animate-in fade-in zoom-in-95 duration-300">
                    <div className="flex justify-between items-center"><h2 className="text-2xl font-black uppercase tracking-tight">{initialData ? 'Wysig' : 'Nuwe'} Uitslag</h2><button type="button" onClick={onCancel} className="bg-slate-50 p-3 rounded-full"><Icon name="x" /></button></div>
                    
                    <div className="space-y-6">
                        <div className="grid grid-cols-2 gap-4">
                            <Inp label="Teenstander" val={formData.opponent} set={(v) => setFormData({...formData, opponent: v})} />
                            <Inp label="Datum" type="date" val={formData.date} set={(v) => setFormData({...formData, date: v})} />
                        </div>
                        <div className="bg-slate-900 rounded-[2rem] p-8 text-white text-center">
                            <p className="text-[10px] font-black tracking-widest text-white/30 mb-4">BIG TABLE SCORE</p>
                            <div className="flex items-center justify-center gap-8">
                                <div><label className="block text-[8px] font-black text-white/40 mb-2">ONS</label><input type="number" className="w-24 text-center text-6xl font-black bg-transparent outline-none border-b-4 border-white/10" value={formData.ourScore} onChange={e => setFormData({...formData, ourScore: e.target.value})} /></div>
                                <div className="text-4xl font-black text-white/10 mt-8">-</div>
                                <div><label className="block text-[8px] font-black text-white/40 mb-2">HULLE</label><input type="number" className="w-24 text-center text-6xl font-black bg-transparent outline-none border-b-4 border-white/10" value={formData.opponentScore} onChange={e => setFormData({...formData, opponentScore: e.target.value})} /></div>
                            </div>
                        </div>
                        <Inp label="Plek" placeholder="Bv. Montana" val={formData.location} set={(v) => setFormData({...formData, location: v})} />
                        
                        <div className="pt-6 border-t border-slate-50">
                            <h3 className="text-xs font-black uppercase mb-4 flex items-center gap-2"><Icon name="user" size={16} /> Speler Stats</h3>
                            <div className="space-y-2 mb-4">
                                {formData.scorers.map((s, i) => (
                                    <div key={i} className="flex justify-between bg-slate-50 p-3 rounded-2xl text-xs font-black">
                                        <span>{s.name} ({s.tries}T + {s.points}P)</span>
                                        <button type="button" onClick={() => { const up = [...formData.scorers]; up.splice(i, 1); setFormData({...formData, scorers: up}); }} className="text-red-400"><Icon name="trash-2" size={14}/></button>
                                    </div>
                                ))}
                            </div>
                            <div className="flex gap-2 bg-slate-50 p-3 rounded-2xl items-end">
                                <div className="flex-1"><label className="text-[8px] font-black text-slate-400 ml-1">Naam</label><input className="w-full p-2 rounded-xl border-none text-xs font-black" value={newS.name} onChange={e => setNewS({...newS, name: e.target.value})} /></div>
                                <div className="w-16"><label className="text-[8px] font-black text-slate-400 ml-1 text-center block">Drieë</label><input type="number" className="w-full p-2 rounded-xl text-center text-xs font-black" value={newS.tries} onChange={e => setNewS({...newS, tries: e.target.value})} /></div>
                                <button type="button" onClick={() => { if(!newS.name) return; setFormData({...formData, scorers: [...formData.scorers, newS]}); setNewS({name:'', tries:1, points:0}); }} className={`${team.color} text-white p-2.5 rounded-xl shadow-lg`}><Icon name="user-plus" size={18} /></button>
                            </div>
                        </div>
                    </div>
                    <button type="submit" className={`w-full py-5 rounded-[2rem] text-white font-black text-sm uppercase tracking-[0.3em] shadow-2xl ${team.color}`}>Stoor Uitslag</button>
                </form>
            );
        }

        function MatchHistory({ team, matches, onEdit, onDelete, searchTerm, setSearchTerm }) {
            const filtered = matches.filter(m => m.opponent.toLowerCase().includes(searchTerm.toLowerCase()));
            return (
                <div className="space-y-4">
                    <div className="relative">
                        <Icon name="search" size={20} className="absolute left-4 top-1/2 -translate-y-1/2 text-slate-300" />
                        <input className="w-full pl-12 pr-6 py-5 rounded-3xl bg-white border-none shadow-sm font-black text-xs uppercase tracking-wider outline-none" placeholder="Soek teenstander..." value={searchTerm} onChange={e => setSearchTerm(e.target.value)} />
                    </div>
                    <div className="space-y-4 pb-12">
                        {filtered.map(m => (
                            <div key={m.id} className="bg-white rounded-3xl p-6 shadow-sm border border-slate-100 flex justify-between items-center group">
                                <div className={`w-2 h-16 rounded-full mr-4 ${parseInt(m.ourScore) > parseInt(m.opponentScore) ? 'bg-green-500' : 'bg-red-400'}`}></div>
                                <div className="flex-1">
                                    <h3 className="font-black text-slate-800 uppercase text-lg tracking-tight">vs {m.opponent}</h3>
                                    <p className="text-[10px] font-black text-slate-400 uppercase tracking-widest">{m.date} • {m.location}</p>
                                </div>
                                <div className="text-right">
                                    <div className="text-2xl font-black text-slate-800 tracking-tighter">{m.ourScore} - {m.opponentScore}</div>
                                    <div className="flex gap-2 mt-2 justify-end opacity-0 group-hover:opacity-100 transition-opacity">
                                        <button onClick={() => onEdit(m)} className="p-2 text-slate-300 hover:text-blue-500"><Icon name="edit-3" size={18}/></button>
                                        <button onClick={() => onDelete(m.id)} className="p-2 text-slate-300 hover:text-red-500"><Icon name="trash-2" size={18}/></button>
                                    </div>
                                </div>
                            </div>
                        ))}
                    </div>
                </div>
            );
        }

        function StatsTable({ team, playerStats }) {
            return (
                <div className="bg-white rounded-[2.5rem] shadow-2xl overflow-hidden border border-slate-100">
                    <div className={`${team.color} p-10 text-white text-center`}>
                        <p className="text-[10px] font-black uppercase tracking-[0.4em] opacity-60 mb-2">Seisoen Ranglys</p>
                        <h2 className="text-4xl font-black tracking-tighter uppercase">{team.nickname} HEROES</h2>
                    </div>
                    <table className="w-full text-left">
                        <thead><tr className="bg-slate-50 border-b border-slate-100 text-[10px] font-black text-slate-400 uppercase tracking-widest"><th className="px-8 py-5">Speler</th><th className="px-4 py-5 text-center">WDS</th><th className="px-4 py-5 text-center">DRIEË</th><th className="px-8 py-5 text-center">PUNTE</th></tr></thead>
                        <tbody className="divide-y divide-slate-50">
                            {playerStats.map((p, i) => (
                                <tr key={p.name} className="hover:bg-slate-50/50">
                                    <td className="px-8 py-6 flex items-center gap-4"><span className={`w-8 h-8 rounded-full flex items-center justify-center text-[10px] font-black ${i===0?'bg-yellow-100 text-yellow-700':'bg-slate-100 text-slate-400'}`}>{i+1}</span><span className="font-black text-slate-800 text-sm">{p.name}</span></td>
                                    <td className="px-4 py-6 text-center text-xs font-bold text-slate-400">{p.matchesPlayed}</td>
                                    <td className="px-4 py-6 text-center font-black text-slate-800">{p.tries}</td>
                                    <td className="px-8 py-6 text-center"><span className={`${team.color} text-white px-4 py-1.5 rounded-2xl text-[10px] font-black shadow-lg`}>{p.totalPoints}</span></td>
                                </tr>
                            ))}
                        </tbody>
                    </table>
                </div>
            );
        }

        const StatItem = ({ val, label, color }) => (
            <div className="text-center">
                <div className={`text-4xl font-black ${color}`}>{val}</div>
                <div className="text-[10px] font-black text-slate-400 uppercase tracking-widest mt-1">{label}</div>
            </div>
        );

        const Inp = ({ label, type = "text", val, set, placeholder = "" }) => (
            <div>
                <label className="block text-[9px] font-black text-slate-400 uppercase tracking-widest mb-1.5 ml-1">{label}</label>
                <input type={type} className="w-full p-4 bg-slate-50 rounded-2xl border-none outline-none font-black text-slate-800 text-sm focus:ring-4 focus:ring-blue-50" placeholder={placeholder} value={val} onChange={e => set(e.target.value)} />
            </div>
        );

        const NavBtn = ({ active, onClick, icon, label, team }) => (
            <button onClick={onClick} className={`flex flex-col items-center gap-1 transition-all ${active ? team.text : 'text-slate-300'}`}>
                <div className={`transition-all duration-500 ${active ? 'scale-125 -translate-y-2' : ''}`}><Icon name={icon} size={22} /></div>
                <span className="text-[9px] font-black uppercase tracking-widest">{label}</span>
            </button>
        );

        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(<App />);
    </script>
</body>
</html>
