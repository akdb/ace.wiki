## game_timer
Taken from asss's core/game_timer.c (by grelminar)

This is asss's standard module for a simple countdown timer to run games with.
There are four commands, a callback, and arena data. Additionally, extra-code
blocks are used to register and clean up a timer.

If any interface is unobtainable, it will safely release any interfaces
obtained up to that point, and log why it cannot load. (Most modules do not
do this, causing confusion and adding debug messages after the fact, not
to mention blocking some modules from unloading due to their interfaces
never being released.)

### Input
```
$#module game_timer

#define MAXWARNMSGS 5

#include <string.h>
#include <stdlib.h>
#include <stdio.h>

$#arenadata
	int gamelen;
	int enabled;
	ticks_t timeout;
	ticks_t warnmsgs[MAXWARNMSGS];
$#endarenadata


$#callback global CB_ARENAACTION
local void ArenaAction(Arena *arena, int action)
{
	int i, savedlen;
	const char *warnvals, *tmp = NULL;
	char num[16];
	$usearenadata(td, arena);

	if (action == AA_CREATE)
		memset(td, 0, sizeof(*td));

	if (action == AA_CREATE || action == AA_CONFCHANGED)
	{
		/* FIXME: document this setting */
		warnvals = cfg->GetStr(arena->cfg, "Misc", "TimerWarnings");
		for (i = 0; i < MAXWARNMSGS; i++)
			td->warnmsgs[i] = 0;
		if (warnvals)
			for (i = 0; i < MAXWARNMSGS && strsplit(warnvals, " ,", num, sizeof(num), &tmp); i++)
				td->warnmsgs[i] = strtol(num, NULL, 0);

		savedlen = td->gamelen;
		/* cfghelp: Misc:TimedGame, arena, int, def: 0
		 * How long the game timer lasts (in ticks). Zero to disable. */
		td->gamelen = cfg->GetInt(arena->cfg, "Misc", "TimedGame", 0);
		if (action == AA_CREATE && td->gamelen)
		{
			td->enabled = 1;
			td->timeout = TICK_MAKE(current_ticks()+td->gamelen);
		}
		else if (action == AA_CONFCHANGED && !savedlen && td->gamelen)
		{
			/* switch to timedgame immediately */
			td->enabled = 1;
			td->timeout = TICK_MAKE(current_ticks()+td->gamelen);
		}
	}
	else if (action == AA_DESTROY)
	{
		td->enabled = 0;
		td->timeout = 0;
	}
}
$#endcallback


$#command global time
"Targets: none\n"
"Args: none\n"
"Returns amount of time left in current game.\n"
local void Ctime(const char *cmd, const char *params, Player *p, const Target *target)
{
	Arena *arena = p->arena;
	int tout;
	$usearenadata(td, arena);
	char time_string[40];

	if (td->enabled)
	{
		tout = TICK_DIFF(td->timeout, current_ticks());
		get_time_string(tout, time_string);
		chat->SendMessage(p, "Time left: %s.", time_string);
	}
	else if (td->timeout)
	{
		 get_time_string(td->timeout, time_string);
		 chat->SendMessage(p, "Timer paused at: %s.", time_string);
	}
	else
		chat->SendMessage(p, "Time left: 0 seconds.");
}
$#endcommand



$#command global timer
"Targets: none\n"
"Args: <minutes>[:<seconds>]\n"
"Set arena timer to minutes:seconds, only in arenas with TimedGame setting\n"
"off. Note, that the seconds part is optional, but minutes must always\n"
"be defined (even if zero). If successful, server replies with ?time response.\n"
local void Ctimer(const char *cmd, const char *params, Player *p, const Target *target)
{
	Arena *arena = p->arena;
	int mins = 0, secs = 0;
	$usearenadata(td, arena);

	if (td->gamelen == 0)
	{
		char *end;
		mins = strtol(params, &end, 10);
		if (end != params)
		{
			if ((end = strchr(end, ':')))
				secs = strtol(end+1, NULL, 10);
			td->enabled = 1;
			td->timeout = TICK_MAKE(current_ticks()+(60*100*mins)+(100*secs));
			Ctime(cmd, params, p, target);
		}
		else chat->SendMessage(p, "timer format is: '?timer mins[:secs]'");
	}
	else chat->SendMessage(p, "Timer is fixed to Misc:TimedGame setting.");
}
$#endcommand


$#command global timereset
"Targets: none\n"
"Args: none\n"
"Reset a timed game, but only in arenas with Misc:TimedGame in use.\n"
local void Ctimereset(const char *cmd, const char *params, Player *p, const Target *target)
{
	Arena *arena = p->arena;
	$usearenadata(td, arena);
	ticks_t gamelen = td->gamelen;

	if (gamelen)
	{
		td->timeout = TICK_MAKE(current_ticks() + gamelen);
		Ctime(cmd, params, p, target);
	}
}
$#endcommand


$#command global pausetimer
"Targets: none\n"
"Args: none\n"
"Toggles the timer between paused and unpaused. The timer must have been\n"
"created with ?timer.\n"

local void Cpausetimer(const char *cmd, const char *params, Player *p, const Target *target)
{
	Arena *arena = p->arena;
	$usearenadata(td, arena);
	char time_string[40];

	if (td->gamelen) return;

	if (td->enabled)
	{
		td->enabled = 0;
		td->timeout -= current_ticks();
		get_time_string(td->timeout, time_string);
		chat->SendMessage(p,"Timer paused at: %s.", time_string);
	}
	else if (td->timeout)
	{
		get_time_string(td->timeout, time_string);
		chat->SendMessage(p,"Timer resumed at: %s", time_string);
		td->enabled = 1;
		td->timeout += current_ticks();
	}
}
$#endcommand

$#load last
	ml->SetTimer(TimerMaster, 100, 100, NULL, NULL);
$#endload

$#unload first
	ml->ClearTimer(TimerMaster, NULL);
$#endunload


local void get_time_string(ticks_t time, char *buf)
{
	int mins = time/60/100;
	int secs = (time/100)%60;

	if (mins)
	{
		if (mins == 1)
		{
			buf += sprintf(buf, "1 minute and ");
		}
		else
		{
			buf += sprintf(buf, "%d minutes and ", mins);
		}
	}

	if (secs == 1)
	{
		sprintf(buf, "1 second");
	}
	else
	{
		sprintf(buf, "%d seconds", secs);
	}

}

local int TimerMaster(void *nothing)
{
	ticks_t now = current_ticks();
	int j;
	Link *link;
	Arena *arena;

	aman->Lock();
	FOR_EACH_ARENA(arena)
	{
		$usearenadata(td, arena);
		if (td->enabled && TICK_GT(now, td->timeout))
		{
			lm->LogA(L_DRIVEL, "game_timer", arena, "timer expired");
			DO_CBS(CB_TIMESUP, arena, GameTimerFunc, (arena));
			chat->SendArenaSoundMessage(arena, SOUND_HALLELLULA, "NOTICE: Game over");
			if (td->gamelen)
				td->timeout = TICK_MAKE(now+td->gamelen);
			else
			{
				td->enabled = 0;
				td->timeout = 0;
			}
		}
		else if (td->enabled)
		{
			now = TICK_DIFF(td->timeout, current_ticks())/100;
			for (j = 0; j < MAXWARNMSGS; j++)
				if (now && td->warnmsgs[j] == now)
				{
					if (!(td->warnmsgs[j]%60))
						chat->SendArenaMessage(arena, "NOTICE: %u minute%s remaining.", now/60, now == 60 ? "" : "s");
					else
						chat->SendArenaMessage(arena, "NOTICE: %u seconds remaining.", now);
				}
		}
	}
	aman->Unlock();
	return TRUE;
}
```

### Output
```c
#include "asss.h"
#include <stdio.h>

#include <stdlib.h>

#include <string.h>

#define MAXWARNMSGS 5

local Imodman *mm;
local Ilogman *lm = 0;
local Iconfig *cfg = 0;
local Icmdman *cmd = 0;
local Iarenaman *aman = 0;
local Ichat *chat = 0;
local Imainloop *ml = 0;

local helptext_t time_help = 
"Targets: none\n"
"Args: none\n"
"Returns amount of time left in current game.\n";

local helptext_t timer_help = 
"Targets: none\n"
"Args: <minutes>[:<seconds>]\n"
"Set arena timer to minutes:seconds, only in arenas with TimedGame setting\n"
"off. Note, that the seconds part is optional, but minutes must always\n"
"be defined (even if zero). If successful, server replies with ?time response.\n";

local helptext_t timereset_help = 
"Targets: none\n"
"Args: none\n"
"Reset a timed game, but only in arenas with Misc:TimedGame in use.\n";

local helptext_t pausetimer_help = 
"Targets: none\n"
"Args: none\n"
"Toggles the timer between paused and unpaused. The timer must have been\n"
"created with ?timer.\n";

local void ArenaAction(Arena *arena, int action);
local void Ctime(const char *cmd, const char *params, Player *p, const Target *target);
local void Ctimer(const char *cmd, const char *params, Player *p, const Target *target);
local void Ctimereset(const char *cmd, const char *params, Player *p, const Target *target);
local void Cpausetimer(const char *cmd, const char *params, Player *p, const Target *target);
local void get_time_string(ticks_t time, char *buf);
local int TimerMaster(void *nothing);


local int arenaDataKey = -1;
typedef struct arenadata 
{
	int gamelen;
	int enabled;
	ticks_t timeout;
	ticks_t warnmsgs[MAXWARNMSGS];
} arenadata;

void ArenaAction(Arena *arena, int action)
{
	int i, savedlen;
	const char *warnvals, *tmp = NULL;
	char num[16];
	arenadata *td = arena ? P_ARENA_DATA(arena, arenaDataKey) : NULL;

	if (action == AA_CREATE)
		memset(td, 0, sizeof(*td));

	if (action == AA_CREATE || action == AA_CONFCHANGED)
	{
		/* FIXME: document this setting */
		warnvals = cfg->GetStr(arena->cfg, "Misc", "TimerWarnings");
		for (i = 0; i < MAXWARNMSGS; i++)
			td->warnmsgs[i] = 0;
		if (warnvals)
			for (i = 0; i < MAXWARNMSGS && strsplit(warnvals, " ,", num, sizeof(num), &tmp); i++)
				td->warnmsgs[i] = strtol(num, NULL, 0);

		savedlen = td->gamelen;
		/* cfghelp: Misc:TimedGame, arena, int, def: 0
		 * How long the game timer lasts (in ticks). Zero to disable. */
		td->gamelen = cfg->GetInt(arena->cfg, "Misc", "TimedGame", 0);
		if (action == AA_CREATE && td->gamelen)
		{
			td->enabled = 1;
			td->timeout = TICK_MAKE(current_ticks()+td->gamelen);
		}
		else if (action == AA_CONFCHANGED && !savedlen && td->gamelen)
		{
			/* switch to timedgame immediately */
			td->enabled = 1;
			td->timeout = TICK_MAKE(current_ticks()+td->gamelen);
		}
	}
	else if (action == AA_DESTROY)
	{
		td->enabled = 0;
		td->timeout = 0;
	}
}

void Ctime(const char *cmd, const char *params, Player *p, const Target *target)
{
	Arena *arena = p->arena;
	int tout;
	arenadata *td = arena ? P_ARENA_DATA(arena, arenaDataKey) : NULL;
	char time_string[40];

	if (td->enabled)
	{
		tout = TICK_DIFF(td->timeout, current_ticks());
		get_time_string(tout, time_string);
		chat->SendMessage(p, "Time left: %s.", time_string);
	}
	else if (td->timeout)
	{
		 get_time_string(td->timeout, time_string);
		 chat->SendMessage(p, "Timer paused at: %s.", time_string);
	}
	else
		chat->SendMessage(p, "Time left: 0 seconds.");
}

void Ctimer(const char *cmd, const char *params, Player *p, const Target *target)
{
	Arena *arena = p->arena;
	int mins = 0, secs = 0;
	arenadata *td = arena ? P_ARENA_DATA(arena, arenaDataKey) : NULL;

	if (td->gamelen == 0)
	{
		char *end;
		mins = strtol(params, &end, 10);
		if (end != params)
		{
			if ((end = strchr(end, ':')))
				secs = strtol(end+1, NULL, 10);
			td->enabled = 1;
			td->timeout = TICK_MAKE(current_ticks()+(60*100*mins)+(100*secs));
			Ctime(cmd, params, p, target);
		}
		else chat->SendMessage(p, "timer format is: '?timer mins[:secs]'");
	}
	else chat->SendMessage(p, "Timer is fixed to Misc:TimedGame setting.");
}

void Ctimereset(const char *cmd, const char *params, Player *p, const Target *target)
{
	Arena *arena = p->arena;
	arenadata *td = arena ? P_ARENA_DATA(arena, arenaDataKey) : NULL;
	ticks_t gamelen = td->gamelen;

	if (gamelen)
	{
		td->timeout = TICK_MAKE(current_ticks() + gamelen);
		Ctime(cmd, params, p, target);
	}
}

void Cpausetimer(const char *cmd, const char *params, Player *p, const Target *target)
{
	Arena *arena = p->arena;
	arenadata *td = arena ? P_ARENA_DATA(arena, arenaDataKey) : NULL;
	char time_string[40];

	if (td->gamelen) return;

	if (td->enabled)
	{
		td->enabled = 0;
		td->timeout -= current_ticks();
		get_time_string(td->timeout, time_string);
		chat->SendMessage(p,"Timer paused at: %s.", time_string);
	}
	else if (td->timeout)
	{
		get_time_string(td->timeout, time_string);
		chat->SendMessage(p,"Timer resumed at: %s", time_string);
		td->enabled = 1;
		td->timeout += current_ticks();
	}
}

void get_time_string(ticks_t time, char *buf)
{
	int mins = time/60/100;
	int secs = (time/100)%60;

	if (mins)
	{
		if (mins == 1)
		{
			buf += sprintf(buf, "1 minute and ");
		}
		else
		{
			buf += sprintf(buf, "%d minutes and ", mins);
		}
	}

	if (secs == 1)
	{
		sprintf(buf, "1 second");
	}
	else
	{
		sprintf(buf, "%d seconds", secs);
	}

}

int TimerMaster(void *nothing)
{
	ticks_t now = current_ticks();
	int j;
	Link *link;
	Arena *arena;

	aman->Lock();
	FOR_EACH_ARENA(arena)
	{
		arenadata *td = arena ? P_ARENA_DATA(arena, arenaDataKey) : NULL;
		if (td->enabled && TICK_GT(now, td->timeout))
		{
			lm->LogA(L_DRIVEL, "game_timer", arena, "timer expired");
			DO_CBS(CB_TIMESUP, arena, GameTimerFunc, (arena));
			chat->SendArenaSoundMessage(arena, SOUND_HALLELLULA, "NOTICE: Game over");
			if (td->gamelen)
				td->timeout = TICK_MAKE(now+td->gamelen);
			else
			{
				td->enabled = 0;
				td->timeout = 0;
			}
		}
		else if (td->enabled)
		{
			now = TICK_DIFF(td->timeout, current_ticks())/100;
			for (j = 0; j < MAXWARNMSGS; j++)
				if (now && td->warnmsgs[j] == now)
				{
					if (!(td->warnmsgs[j]%60))
						chat->SendArenaMessage(arena, "NOTICE: %u minute%s remaining.", now/60, now == 60 ? "" : "s");
					else
						chat->SendArenaMessage(arena, "NOTICE: %u seconds remaining.", now);
				}
		}
	}
	aman->Unlock();
	return TRUE;
}

EXPORT int MM_game_timer(int action, Imodman *_mm, Arena *arena)
{
	int failedLoad = FALSE;
	if (action == MM_LOAD)
	{

		mm = _mm;
		lm = mm->GetInterface(I_LOGMAN, ALLARENAS);
		if (!lm)
			return MM_FAIL;
		cfg = mm->GetInterface(I_CONFIG, ALLARENAS);
		if (!cfg)
		{
			lm->Log(L_ERROR, "<game_timer> error obtaining required interface I_CONFIG " I_CONFIG);
			failedLoad = TRUE;
			goto ace_fail_load;
		}
		cmd = mm->GetInterface(I_CMDMAN, ALLARENAS);
		if (!cmd)
		{
			lm->Log(L_ERROR, "<game_timer> error obtaining required interface I_CMDMAN " I_CMDMAN);
			failedLoad = TRUE;
			goto ace_fail_load;
		}
		aman = mm->GetInterface(I_ARENAMAN, ALLARENAS);
		if (!aman)
		{
			lm->Log(L_ERROR, "<game_timer> error obtaining required interface I_ARENAMAN " I_ARENAMAN);
			failedLoad = TRUE;
			goto ace_fail_load;
		}
		chat = mm->GetInterface(I_CHAT, ALLARENAS);
		if (!chat)
		{
			lm->Log(L_ERROR, "<game_timer> error obtaining required interface I_CHAT " I_CHAT);
			failedLoad = TRUE;
			goto ace_fail_load;
		}
		ml = mm->GetInterface(I_MAINLOOP, ALLARENAS);
		if (!ml)
		{
			lm->Log(L_ERROR, "<game_timer> error obtaining required interface I_MAINLOOP " I_MAINLOOP);
			failedLoad = TRUE;
			goto ace_fail_load;
		}
		arenaDataKey = aman->AllocateArenaData(sizeof(arenadata));
		if (arenaDataKey == -1)
		{
			lm->Log(L_ERROR, "<game_timer> unable to register arena-data");
			failedLoad = TRUE;
			goto ace_fail_load;
		}

		mm->RegCallback(CB_ARENAACTION, ArenaAction, ALLARENAS);
		cmd->AddCommand("time", Ctime, ALLARENAS, time_help);
		cmd->AddCommand("timer", Ctimer, ALLARENAS, timer_help);
		cmd->AddCommand("timereset", Ctimereset, ALLARENAS, timereset_help);
		cmd->AddCommand("pausetimer", Cpausetimer, ALLARENAS, pausetimer_help);

		ml->SetTimer(TimerMaster, 100, 100, NULL, NULL);

		return MM_OK;
	}
	else if (action == MM_UNLOAD)
	{

		ml->ClearTimer(TimerMaster, NULL);

		cmd->RemoveCommand("time", Ctime, ALLARENAS);
		cmd->RemoveCommand("timer", Ctimer, ALLARENAS);
		cmd->RemoveCommand("timereset", Ctimereset, ALLARENAS);
		cmd->RemoveCommand("pausetimer", Cpausetimer, ALLARENAS);
		mm->UnregCallback(CB_ARENAACTION, ArenaAction, ALLARENAS);
ace_fail_load:

		if (arenaDataKey != -1)
			aman->FreeArenaData(arenaDataKey);
		mm->ReleaseInterface(lm);
		mm->ReleaseInterface(cfg);
		mm->ReleaseInterface(cmd);
		mm->ReleaseInterface(aman);
		mm->ReleaseInterface(chat);
		mm->ReleaseInterface(ml);
		if (failedLoad)
			return MM_FAIL;
		else
			return MM_OK;
	}
	return MM_FAIL;
}
```
