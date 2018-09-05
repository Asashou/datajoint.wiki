1. "argparse": this library is for supporting the writing of user-friendly command lines<br />
2. "os": this is short for operating system</br>
.               argparse and os might be imported by default<br/>
3. from . import util<br/>
from .util import (dropall, erd, lsdb, lstables, mixin, cf, wintitle,
                   key2datapath, key2datafname, prettyfigure, AUXCHANS)<br/>
.                 HAVE NO IDEA WHAT IS THIS<br/>
<br/>
ratio_of_gaussians function <br/>
def ratio_of_gaussians(x, kc, wc, ks, ws):
    """
    Ratio of Gaussians model (Cavanaugh et al. 2002 J Neurophysiol)
        kc: gain center
        wc: width center (sigma)
        ks: gain surround
        ws: width surround (sigma)
    """
    # min_pars = np.array([0,0,0,0])
    # max_pars = np.array([500,80,500,100])
    # fit_pars = np.array([kc,wc,ks,ws])
    # if any(fit_pars < min_pars) or any(fit_pars > max_pars):
        # y = 1e16
        # return y
    Lc = erf(x/wc) ** 2
    Ls = erf(x/ws) ** 2
    y = kc*Lc / (1 + ks*Ls)
    return y

<br/>
sum_of_gaussians function <br/>
def sum_of_gaussians(x, dp, rp, rn, ro, sigma):
    """ORITUNE  sum of two gaussians living on a circle, for orientation tuning
        x are the orientations, bet 0 and 360.
        dp is the preferred direction (bet 0 and 360)
        rp is the response to the preferred direction;
        rn is the response to the opposite direction;
        ro is the background response (useful only in some cases)
        sigma is the tuning width;
    """
    angles_p = 180 / pi * np.angle(np.exp(1j*(x-dp) * pi / 180))
    angles_n = 180 / pi * np.angle(np.exp(1j*(x-dp+180) * pi / 180))
    y = (ro +
         rp * np.exp(-angles_p**2 / (2 * sigma**2)) +
         rn * np.exp(-angles_n**2 / (2 * sigma**2)))
    return y
