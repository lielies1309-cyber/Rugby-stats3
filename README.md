import React, { useState, useEffect, useMemo } from 'react';
import { initializeApp } from 'firebase/app';
import { 
  getFirestore, 
  collection, 
  doc, 
  setDoc, 
  onSnapshot, 
  addDoc, 
  updateDoc, 
  deleteDoc, 
  query 
} from 'firebase/firestore';
import { 
  getAuth, 
  signInAnonymously, 
  signInWithCustomToken, 
  onAuthStateChanged 
} from 'firebase/auth';
import { 
  Trophy, 
  Plus, 
  History, 
  BarChart2, 
  Home, 
  ChevronLeft, 
  Trash2, 
  Edit3, 
  Save, 
  X, 
  Calendar, 
  MapPin, 
  Users,
  Search,
  UserPlus,
  User,
  ChevronRight
} from 'lucide-react';

// --- Firebase Configuration ---
const firebaseConfig = JSON.parse(__firebase_config);
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'rugby-stats-3';

const TEAMS = {
  POORT: { 
    id: 'poort', 
    name: 'Laerskool Die Poort', 
    color: 'bg-blue-600', 
    text: 'text-blue-600', 
    border: 'border-blue-600',
    hover: 'hover:bg-blue-700',
    nickname: 'Blou Treine'
  },
  MAGALIES: { 
    id: 'magalies', 
    name: 'Laerskool Magalieskruin', 
    color: 'bg-green-600', 
    text: 'text-green-600', 
    border: 'border-green-600',
    hover: 'hover:bg-green-700',
    nickname: 'Groen Masjiene'
  }
};

export default function App() {
  const [selectedTeam, setSelectedTeam] = useState(null);
  const [user, setUser] = useState(null);
  const [view, setView] = useState('home'); // home, entry, history, stats
  const [matches, setMatches] = useState([]);
  const [searchTerm, setSearchTerm] = useState('');
  const [isEditing, setIsEditing] = useState(null);

  // Auth Initialization
  useEffect(() => {
    const initAuth = async () => {
      if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
        await signInWithCustomToken(auth, __initial_auth_token);
      } else {
        await signInAnonymously(auth);
      }
    };
    initAuth();
    const unsubscribe = onAuthStateChanged(auth, setUser);
    return () => unsubscribe();
  }, []);

  // Sync Matches for Selected Team
  useEffect(() => {
    if (!user || !selectedTeam) return;

    const matchesRef = collection(db, 'artifacts', appId, 'public', 'data', `matches_${selectedTeam.id}`);
    const unsubscribe = onSnapshot(matchesRef, (snapshot) => {
      const matchData = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      matchData.sort((a, b) => new Date(b.date) - new Date(a.date));
      setMatches(matchData);
    }, (error) => {
      console.error("Firestore error:", error);
    });

    return () => unsubscribe();
  }, [user, selectedTeam]);

  // Derived Player Stats Table logic
  const playerStats = useMemo(() => {
    const stats = {};
    matches.forEach(m => {
      if (!m.scorers || !Array.isArray(m.scorers)) return;
      m.scorers.forEach(s => {
        const name = s.name.trim();
        if (!name) return;
        if (!stats[name]) stats[name] = { name, tries: 0, extraPoints: 0, totalPoints: 0, matchesPlayed: 0 };
        stats[name].tries += parseInt(s.tries || 0);
        stats[name].extraPoints += parseInt(s.points || 0); 
        stats[name].totalPoints += (parseInt(s.tries || 0) * 5) + parseInt(s.points || 0);
        stats[name].matchesPlayed += 1;
      });
    });
    return Object.values(stats).sort((a, b) => b.totalPoints - a.totalPoints);
  }, [matches]);

  const handleSaveMatch = async (matchData) => {
    if (!selectedTeam) return;
    const matchesRef = collection(db, 'artifacts', appId, 'public', 'data', `matches_${selectedTeam.id}`);
    
    try {
      if (isEditing) {
        const docRef = doc(db, 'artifacts', appId, 'public', 'data', `matches_${selectedTeam.id}`, isEditing);
        await updateDoc(docRef, matchData);
        setIsEditing(null);
      } else {
        await addDoc(matchesRef, {
          ...matchData,
          createdAt: new Date().toISOString()
        });
      }
      setView('history');
    } catch (e) {
      console.error("Error saving match:", e);
    }
  };

  const handleDeleteMatch = async (id) => {
    if (!confirm('Are you sure you want to delete this match?')) return;
    const docRef = doc(db, 'artifacts', appId, 'public', 'data', `matches_${selectedTeam.id}`, id);
    await deleteDoc(docRef);
  };

  const handleEditMatch = (match) => {
    setIsEditing(match.id);
    setView('entry');
  };

  if (!selectedTeam) {
    return (
      <div className="min-h-screen bg-slate-50 flex flex-col items-center justify-center p-4">
        <div className="max-w-md w-full text-center space-y-8">
          <div className="flex flex-col items-center">
            <div className="bg-white p-4 rounded-full shadow-lg mb-4">
              <Trophy className="w-12 h-12 text-yellow-500" />
            </div>
            <h1 className="text-4xl font-black text-slate-800 tracking-tight">Rugby Stats3</h1>
            <p className="text-slate-500 mt-2 font-medium uppercase tracking-widest text-[10px]">Kies jou span om te begin</p>
          </div>

          <div className="grid gap-4 w-full">
            <button 
              onClick={() => setSelectedTeam(TEAMS.POORT)}
              className="group bg-white p-6 rounded-2xl shadow-md hover:shadow-xl transition-all border-l-8 border-blue-600 flex items-center justify-between"
            >
              <div className="text-left">
                <h2 className="text-xl font-black text-blue-600 uppercase">Die Poort</h2>
                <p className="text-slate-400 text-sm font-bold tracking-wide">BLOU TREINE (Divan)</p>
              </div>
              <ChevronRight className="w-6 h-6 text-blue-600" />
            </button>

            <button 
              onClick={() => setSelectedTeam(TEAMS.MAGALIES)}
              className="group bg-white p-6 rounded-2xl shadow-md hover:shadow-xl transition-all border-l-8 border-green-600 flex items-center justify-between"
            >
              <div className="text-left">
                <h2 className="text-xl font-black text-green-600 uppercase">Magalieskruin</h2>
                <p className="text-slate-400 text-sm font-bold tracking-wide">GROEN MASJIENE (Liam)</p>
              </div>
              <ChevronRight className="w-6 h-6 text-green-600" />
            </button>
          </div>
          
          <div className="pt-8">
            <p className="text-[10px] text-slate-400 font-black uppercase tracking-[0.2em]">Kameeldrift East • Pretoria</p>
          </div>
        </div>
      </div>
    );
  }

  return (
    <div className="min-h-screen bg-slate-50 flex flex-col pb-24">
      <header className={`${selectedTeam.color} text-white p-4 shadow-lg sticky top-0 z-10`}>
        <div className="flex items-center justify-between max-w-2xl mx-auto">
          <button onClick={() => setSelectedTeam(null)} className="p-1 hover:bg-white/20 rounded-lg">
            <Home className="w-6 h-6" />
          </button>
          <div className="text-center">
            <h1 className="text-sm font-black uppercase tracking-widest">{selectedTeam.name}</h1>
            <p className="text-[10px] font-bold opacity-80 uppercase tracking-tighter">{selectedTeam.nickname}</p>
          </div>
          <div className="w-8"></div>
        </div>
      </header>

      <main className="flex-1 max-w-2xl w-full mx-auto p-4">
        {view === 'entry' && (
          <MatchEntryForm 
            team={selectedTeam} 
            onSave={handleSaveMatch} 
            initialData={isEditing ? matches.find(m => m.id === isEditing) : null}
            onCancel={() => { setView('history'); setIsEditing(null); }}
          />
        )}
        {view === 'history' && (
          <MatchHistory 
            matches={matches} 
            team={selectedTeam} 
            onEdit={handleEditMatch} 
            onDelete={handleDeleteMatch}
            searchTerm={searchTerm}
            setSearchTerm={setSearchTerm}
          />
        )}
        {view === 'stats' && (
          <StatsTable team={selectedTeam} playerStats={playerStats} />
        )}
        {view === 'home' && (
          <Dashboard team={selectedTeam} matches={matches} setView={setView} playerStats={playerStats} />
        )}
      </main>

      <nav className="fixed bottom-0 left-0 right-0 bg-white border-t border-slate-200 px-4 py-3 shadow-2xl z-20">
        <div className="max-w-2xl mx-auto flex justify-around items-center">
          <NavButton active={view === 'home'} onClick={() => setView('home')} icon={<Home />} label="Home" team={selectedTeam} />
          <NavButton active={view === 'history'} onClick={() => setView('history')} icon={<History />} label="Matches" team={selectedTeam} />
          <button 
            onClick={() => setView('entry')}
            className={`-mt-12 w-16 h-16 rounded-full shadow-lg flex items-center justify-center text-white transition-transform active:scale-95 border-4 border-white ${selectedTeam.color}`}
          >
            <Plus className="w-8 h-8" />
          </button>
          <NavButton active={view === 'stats'} onClick={() => setView('stats')} icon={<Trophy />} label="Rankings" team={selectedTeam} />
          <NavButton active={false} onClick={() => setSelectedTeam(null)} icon={<Users />} label="Teams" team={selectedTeam} />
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
      <div className="bg-white rounded-2xl p-6 shadow-sm border border-slate-100">
        <h2 className="text-xl font-black text-slate-800 mb-4 uppercase tracking-tight">Season Overview</h2>
        <div className="grid grid-cols-3 gap-4">
          <div className="text-center">
            <div className={`text-3xl font-black ${team.text}`}>{matches.length}</div>
            <div className="text-[10px] text-slate-500 uppercase font-black tracking-wider">Played</div>
          </div>
          <div className="text-center">
            <div className="text-3xl font-black text-green-600">{wins}</div>
            <div className="text-[10px] text-slate-500 uppercase font-black tracking-wider">Wins</div>
          </div>
          <div className="text-center">
            <div className="text-3xl font-black text-slate-300">{matches.length - wins}</div>
            <div className="text-[10px] text-slate-500 uppercase font-black tracking-wider">Loss/Draw</div>
          </div>
        </div>
      </div>

      {topScorer && (
        <div className={`bg-gradient-to-br ${team.id === 'poort' ? 'from-blue-700 to-blue-500' : 'from-green-700 to-green-500'} rounded-3xl p-6 text-white shadow-xl relative overflow-hidden`}>
          <div className="relative z-10 flex justify-between items-center">
            <div>
              <p className="text-white/70 text-[10px] font-black uppercase tracking-[0.2em] mb-1">Top Scorer</p>
              <h3 className="text-3xl font-black tracking-tight">{topScorer.name}</h3>
              <div className="flex gap-4 mt-2">
                <div className="bg-white/20 px-3 py-1 rounded-full text-xs font-bold">{topScorer.totalPoints} Points</div>
                <div className="bg-white/20 px-3 py-1 rounded-full text-xs font-bold">{topScorer.tries} Tries</div>
              </div>
            </div>
            <Trophy className="w-16 h-16 opacity-20 absolute -right-2 top-0" />
          </div>
        </div>
      )}

      {lastMatch ? (
        <div className="bg-white rounded-2xl p-6 shadow-sm border border-slate-100">
          <div className="flex justify-between items-center mb-6">
            <h3 className="font-black text-slate-800 uppercase text-sm tracking-widest">Latest Result</h3>
            <span className="text-[10px] bg-slate-100 text-slate-500 px-3 py-1 rounded-full font-black uppercase tracking-wider">{lastMatch.date}</span>
          </div>
          <div className="flex items-center justify-around py-4">
            <div className="text-center flex-1">
              <div className={`w-16 h-16 ${team.color} rounded-2xl mx-auto flex items-center justify-center text-white font-black text-xl mb-3 shadow-lg`}>
                {team.id === 'poort' ? 'P' : 'M'}
              </div>
              <p className="text-[10px] font-black text-slate-400 uppercase tracking-widest">OURS</p>
            </div>
            <div className="text-5xl font-black text-slate-800 flex gap-4">
              <span>{lastMatch.ourScore}</span>
              <span className="text-slate-200">-</span>
              <span>{lastMatch.opponentScore}</span>
            </div>
            <div className="text-center flex-1">
              <div className="w-16 h-16 bg-slate-50 border border-slate-100 rounded-2xl mx-auto flex items-center justify-center text-slate-300 font-black text-xl mb-3 shadow-inner">
                {lastMatch.opponent?.charAt(0).toUpperCase() || 'O'}
              </div>
              <p className="text-[10px] font-black text-slate-400 uppercase tracking-widest truncate">{lastMatch.opponent}</p>
            </div>
          </div>
          {lastMatch.scorers?.length > 0 && (
            <div className="mt-8 pt-6 border-t border-slate-50">
              <p className="text-[10px] font-black text-slate-400 uppercase tracking-widest mb-3 text-center">Match Scorers</p>
              <div className="flex flex-wrap justify-center gap-2">
                {lastMatch.scorers.map((s, i) => (
                  <span key={i} className="text-[10px] font-black bg-slate-100 px-3 py-1.5 rounded-lg text-slate-600 uppercase tracking-wide">
                    {s.name} <span className="ml-1 opacity-50">({s.tries}T)</span>
                  </span>
                ))}
              </div>
            </div>
          )}
        </div>
      ) : (
        <div className="text-center py-20 bg-white rounded-3xl border-2 border-dashed border-slate-200">
          <p className="text-slate-400 font-bold uppercase text-xs tracking-widest">Geen wedstryde gevind nie</p>
          <button 
            onClick={() => setView('entry')}
            className={`mt-6 inline-flex items-center gap-2 ${team.color} text-white px-8 py-3 rounded-2xl font-black text-xs uppercase tracking-widest shadow-xl`}
          >
            <Plus className="w-4 h-4" /> Voeg Wedstryd By
          </button>
        </div>
      )}
    </div>
  );
}

function MatchEntryForm({ team, onSave, initialData, onCancel }) {
  const [formData, setFormData] = useState(initialData || {
    opponent: '',
    date: new Date().toISOString().split('T')[0],
    location: '',
    ourScore: 0,
    opponentScore: 0,
    scorers: []
  });

  const [newScorer, setNewScorer] = useState({ name: '', tries: 1, points: 0 });

  const addScorer = () => {
    if (!newScorer.name) return;
    setFormData({
      ...formData,
      scorers: [...formData.scorers, newScorer]
    });
    setNewScorer({ name: '', tries: 1, points: 0 });
  };

  const removeScorer = (index) => {
    const updated = [...formData.scorers];
    updated.splice(index, 1);
    setFormData({...formData, scorers: updated});
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    onSave(formData);
  };

  return (
    <div className="space-y-4 pb-12">
      <form onSubmit={handleSubmit} className="bg-white rounded-3xl p-6 shadow-2xl space-y-8 border border-slate-100">
        <div className="flex justify-between items-center">
          <h2 className="text-2xl font-black text-slate-800 uppercase tracking-tight">{initialData ? 'Wysig Wedstryd' : 'Nuwe Uitslag'}</h2>
          <button type="button" onClick={onCancel} className="bg-slate-50 p-3 rounded-full text-slate-400 hover:text-red-500 transition-colors">
            <X className="w-6 h-6" />
          </button>
        </div>

        <div className="space-y-6">
          <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div>
              <label className="block text-[10px] font-black text-slate-400 uppercase tracking-[0.2em] mb-2 ml-1">Teenstander</label>
              <input required className="w-full p-4 bg-slate-50 rounded-2xl border-none focus:ring-4 focus:ring-blue-100 outline-none font-black text-slate-800" placeholder="Naam van Skool" value={formData.opponent} onChange={e => setFormData({...formData, opponent: e.target.value})} />
            </div>
            <div>
              <label className="block text-[10px] font-black text-slate-400 uppercase tracking-[0.2em] mb-2 ml-1">Datum</label>
              <input required type="date" className="w-full p-4 bg-slate-50 rounded-2xl border-none outline-none font-black text-slate-800" value={formData.date} onChange={e => setFormData({...formData, date: e.target.value})} />
            </div>
          </div>

          <div className="bg-slate-900 rounded-[2.5rem] p-8 text-white">
            <p className="text-center text-[10px] font-black tracking-[0.3em] text-white/40 mb-6 uppercase">Big Table Scoreboard</p>
            <div className="flex items-center justify-between gap-8">
              <div className="flex-1 text-center">
                <label className="block text-[10px] font-black text-white/40 uppercase mb-2 tracking-widest">ONS</label>
                <input type="number" className="w-full text-center text-6xl font-black bg-transparent outline-none text-white border-b-4 border-white/10 focus:border-white/40 pb-2" value={formData.ourScore} onChange={e => setFormData({...formData, ourScore: e.target.value})} />
              </div>
              <div className="text-4xl font-black text-white/20 mt-6">-</div>
              <div className="flex-1 text-center">
                <label className="block text-[10px] font-black text-white/40 uppercase mb-2 tracking-widest">HULLE</label>
                <input type="number" className="w-full text-center text-6xl font-black bg-transparent outline-none text-white border-b-4 border-white/10 focus:border-white/40 pb-2" value={formData.opponentScore} onChange={e => setFormData({...formData, opponentScore: e.target.value})} />
              </div>
            </div>
          </div>

          <div>
            <label className="block text-[10px] font-black text-slate-400 uppercase tracking-[0.2em] mb-2 ml-1">Plek / Location</label>
            <input className="w-full p-4 bg-slate-50 rounded-2xl border-none outline-none font-black text-slate-800" placeholder="Pretoria, Tuis, Weg, ens." value={formData.location} onChange={e => setFormData({...formData, location: e.target.value})} />
          </div>

          <div className="pt-6 border-t border-slate-100">
            <h3 className="text-xs font-black text-slate-800 uppercase tracking-[0.2em] mb-6 flex items-center gap-2">
              <User className="w-4 h-4" /> Speler Statistieke
            </h3>
            
            <div className="space-y-3 mb-6">
              {formData.scorers.map((s, idx) => (
                <div key={idx} className="flex items-center justify-between bg-white border-2 border-slate-50 p-4 rounded-2xl shadow-sm">
                  <div>
                    <span className="font-black text-slate-800 uppercase text-sm tracking-wide">{s.name}</span>
                    <p className="text-[10px] text-slate-400 font-black uppercase tracking-widest mt-0.5">{s.tries} Tries • {s.points} Ekstra Punte</p>
                  </div>
                  <button type="button" onClick={() => removeScorer(idx)} className="text-slate-300 hover:text-red-500 p-2 transition-colors">
                    <Trash2 className="w-5 h-5" />
                  </button>
                </div>
              ))}
            </div>

            <div className="bg-slate-50 p-4 rounded-3xl flex flex-wrap gap-3 items-end">
              <div className="flex-[2] min-w-[150px]">
                <label className="block text-[9px] font-black text-slate-400 uppercase tracking-widest mb-1.5 ml-1">Speler Naam</label>
                <input className="w-full p-3 bg-white rounded-xl border-none text-sm font-black text-slate-800" placeholder="Bv. Liam" value={newScorer.name} onChange={e => setNewScorer({...newScorer, name: e.target.value})} />
              </div>
              <div className="flex-1 min-w-[60px]">
                <label className="block text-[9px] font-black text-slate-400 uppercase tracking-widest mb-1.5 text-center">Drieë</label>
                <input type="number" className="w-full p-3 bg-white rounded-xl border-none text-sm text-center font-black text-slate-800" value={newScorer.tries} onChange={e => setNewScorer({...newScorer, tries: e.target.value})} />
              </div>
              <div className="flex-1 min-w-[60px]">
                <label className="block text-[9px] font-black text-slate-400 uppercase tracking-widest mb-1.5 text-center">Punte</label>
                <input type="number" className="w-full p-3 bg-white rounded-xl border-none text-sm text-center font-black text-slate-800" value={newScorer.points} onChange={e => setNewScorer({...newScorer, points: e.target.value})} />
              </div>
              <button type="button" onClick={addScorer} className={`${team.color} text-white p-3.5 rounded-xl shadow-lg active:scale-95 transition-transform`}>
                <UserPlus className="w-5 h-5" />
              </button>
            </div>
          </div>
        </div>

        <button type="submit" className={`w-full py-5 rounded-3xl text-white font-black text-sm uppercase tracking-[0.3em] shadow-2xl transition-all active:scale-95 ${team.color}`}>
          {initialData ? 'OPDATEER' : 'STOOR UITSLAG'}
        </button>
      </form>
    </div>
  );
}

function MatchHistory({ matches, team, onEdit, onDelete, searchTerm, setSearchTerm }) {
  const filteredMatches = matches.filter(m => 
    m.opponent.toLowerCase().includes(searchTerm.toLowerCase()) || 
    m.location.toLowerCase().includes(searchTerm.toLowerCase())
  );

  return (
    <div className="space-y-4">
      <div className="relative">
        <Search className="absolute left-5 top-1/2 -translate-y-1/2 text-slate-400 w-5 h-5" />
        <input 
          className="w-full pl-14 pr-6 py-5 rounded-[2rem] bg-white border-2 border-slate-50 shadow-sm outline-none focus:ring-4 focus:ring-blue-50 font-black text-sm uppercase tracking-wider"
          placeholder="Soek wedstryde..."
          value={searchTerm}
          onChange={e => setSearchTerm(e.target.value)}
        />
      </div>

      <div className="space-y-4 pb-20">
        {filteredMatches.map(match => {
          const isWin = parseInt(match.ourScore) > parseInt(match.opponentScore);
          return (
            <div key={match.id} className="bg-white rounded-3xl p-6 shadow-sm border border-slate-100 relative overflow-hidden group">
              <div className={`absolute left-0 top-0 bottom-0 w-3 ${isWin ? 'bg-green-500' : 'bg-red-400'}`}></div>
              <div className="flex justify-between items-start">
                <div>
                  <h3 className="text-2xl font-black text-slate-800 tracking-tight uppercase">vs {match.opponent}</h3>
                  <div className="flex items-center gap-4 mt-2 text-slate-400 font-black text-[10px] uppercase tracking-widest">
                    <span className="flex items-center"><Calendar className="w-3 h-3 mr-1.5" /> {match.date}</span>
                    <span className="flex items-center"><MapPin className="w-3 h-3 mr-1.5" /> {match.location}</span>
                  </div>
                </div>
                <div className="text-right">
                  <div className="text-3xl font-black text-slate-800 tracking-tighter">{match.ourScore} - {match.opponentScore}</div>
                  <div className={`text-[10px] font-black uppercase tracking-widest mt-1 ${isWin ? 'text-green-600' : 'text-slate-300'}`}>{isWin ? 'OORWINNING' : 'VERLOOR/GELYK'}</div>
                </div>
              </div>
              
              {match.scorers?.length > 0 && (
                <div className="mt-6 flex flex-wrap gap-2">
                  {match.scorers.map((s, idx) => (
                    <span key={idx} className="bg-slate-50 px-3 py-1.5 rounded-xl text-[10px] font-black text-slate-600 uppercase tracking-wide border border-slate-100 shadow-sm">
                      {s.name} <span className="text-slate-300 ml-1">({s.tries}T)</span>
                    </span>
                  ))}
                </div>
              )}

              <div className="flex justify-end gap-6 mt-6 pt-6 border-t border-slate-50 opacity-100 md:opacity-0 group-hover:opacity-100 transition-opacity">
                <button onClick={() => onEdit(match)} className="flex items-center gap-1.5 text-[10px] font-black text-slate-400 hover:text-blue-600 uppercase tracking-widest transition-colors">
                  <Edit3 className="w-4 h-4" /> WYSIG
                </button>
                <button onClick={() => onDelete(match.id)} className="flex items-center gap-1.5 text-[10px] font-black text-slate-400 hover:text-red-500 uppercase tracking-widest transition-colors">
                  <Trash2 className="w-4 h-4" /> SKRAP
                </button>
              </div>
            </div>
          );
        })}
      </div>
    </div>
  );
}

function StatsTable({ team, playerStats }) {
  return (
    <div className="space-y-6">
      <div className="bg-white rounded-[2.5rem] shadow-xl border border-slate-100 overflow-hidden">
        <div className={`${team.color} p-8 text-white text-center relative overflow-hidden`}>
          <div className="relative z-10">
            <p className="text-[10px] font-black uppercase tracking-[0.4em] opacity-60 mb-2">Seisoen Ranglys</p>
            <h2 className="text-4xl font-black tracking-tighter uppercase">{team.nickname} HEROES</h2>
          </div>
          <Trophy className="w-24 h-24 absolute -right-4 -bottom-4 opacity-10" />
        </div>
        
        <div className="overflow-x-auto">
          <table className="w-full">
            <thead>
              <tr className="bg-slate-50 text-left border-b border-slate-100">
                <th className="px-8 py-5 text-[10px] font-black text-slate-400 uppercase tracking-[0.2em]">Speler</th>
                <th className="px-4 py-5 text-[10px] font-black text-slate-400 uppercase text-center tracking-widest">WDS</th>
                <th className="px-4 py-5 text-[10px] font-black text-slate-400 uppercase text-center tracking-widest">DRIEË</th>
                <th className="px-8 py-5 text-[10px] font-black text-slate-400 uppercase text-center tracking-widest">PUNTE</th>
              </tr>
            </thead>
            <tbody className="divide-y divide-slate-50">
              {playerStats.length > 0 ? (
                playerStats.map((player, idx) => (
                  <tr key={player.name} className="hover:bg-slate-50/50 transition-colors">
                    <td className="px-8 py-6">
                      <div className="flex items-center gap-4">
                        <span className={`w-8 h-8 rounded-full flex items-center justify-center text-[10px] font-black shadow-inner ${idx === 0 ? 'bg-yellow-100 text-yellow-700' : idx === 1 ? 'bg-slate-200 text-slate-600' : 'bg-slate-100 text-slate-400'}`}>
                          {idx + 1}
                        </span>
                        <span className="font-black text-slate-800 uppercase text-sm tracking-wide">{player.name}</span>
                      </div>
                    </td>
                    <td className="px-4 py-6 text-center font-bold text-slate-400 text-xs">{player.matchesPlayed}</td>
                    <td className="px-4 py-6 text-center font-black text-slate-800 text-sm">{player.tries}</td>
                    <td className="px-8 py-6 text-center">
                      <span className={`px-5 py-2 rounded-2xl text-xs font-black text-white shadow-lg ${team.color} tracking-wider`}>
                        {player.totalPoints}
                      </span>
                    </td>
                  </tr>
                ))
              ) : (
                <tr>
                  <td colSpan="4" className="px-6 py-24 text-center">
                    <div className="flex flex-col items-center text-slate-200">
                      <Users className="w-16 h-16 mb-4" />
                      <p className="font-black uppercase tracking-widest text-sm">Geen data beskikbaar nie</p>
                    </div>
                  </td>
                </tr>
              )}
            </tbody>
          </table>
        </div>
      </div>
      
      <div className="bg-blue-900 rounded-3xl p-6 text-white shadow-lg border border-white/10">
        <p className="text-[10px] font-black uppercase tracking-[0.3em] text-white/40 mb-2">REËLS VIR PUNTE</p>
        <p className="text-xs font-bold leading-relaxed text-white/80">
          Drieë = 5 Punte elk. Alle skoppunte (doelskoppe/strafskoppe) moet as "Ekstra Punte" bygevoeg word.
        </p>
      </div>
    </div>
  );
}

function NavButton({ active, onClick, icon, label, team }) {
  return (
    <button 
      onClick={onClick}
      className={`flex flex-col items-center gap-1 transition-all ${active ? team.text : 'text-slate-400'}`}
    >
      <div className={`transition-all duration-500 ${active ? 'scale-125 -translate-y-2' : ''}`}>
        {React.cloneElement(icon, { size: 22, strokeWidth: active ? 3 : 2 })}
      </div>
      <span className="text-[9px] font-black uppercase tracking-[0.2em]">{label}</span>
    </button>
  );
}
